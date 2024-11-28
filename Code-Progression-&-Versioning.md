This page serves as a log to track the progression of my code and versions throughout the project. Here, I'll document key updates, changes, and milestones to ensure clear visibility of the development process.

## 🗓️ Version History

### Version 1.0 (27-10-2024)
- **Initial Setup**: Launched the first version of the project.
- Implemented basic fetch functionality for the data from the NASA NeoWs API.
- Created initial data visualizations for NEO characteristics, via a scatterplot <img src="https://github.com/user-attachments/assets/effe4dd8-c956-456b-9970-c4dcc5dee9eb" alt="Screenshot 2024-10-28 170132" width="500"/>

<details open>
<summary><b>Code Snippet: Data Fetch Function</b></summary>

```javascript
const API_KEY = import.meta.env.VITE_NASA_API_KEY

const date = {
    start: '2024-10-19',
    end: '2024-10-26'
}

export const load = async ({ fetch }) => {

    const fetchNeo = async (date) => {
        const response = await fetch(`https://api.nasa.gov/neo/rest/v1/feed?start_date=${date.start}&end_date=${date.end}&api_key=${API_KEY}`)
        const data = await response.json()
        const asteroids = Object.values(data.near_earth_objects).flat()
        return asteroids
    }

    return {
        asteroids:  await fetchNeo(date)
    }
}
```
</details>

<details open>
<summary><b>Code Snippet: D3 Scatterplot</b></summary>

```javascript
// Sort asteroids array to render potentially hazardous asteroids last
const sortedAsteroids = [...asteroids].sort(
    (a, b) => a.is_potentially_hazardous_asteroid - b.is_potentially_hazardous_asteroid
)

// Set up scales
$: xScale = d3.scaleLinear()
    .domain([0, d3.max(asteroids, d => +d.close_approach_data[0].miss_distance.lunar)])
    .range([0, width - margin.left - margin.right])

$: yScale = d3.scaleLinear()
    .domain([0, d3.max(asteroids, d => +d.close_approach_data[0].relative_velocity.kilometers_per_second)])
    .range([height - margin.top - margin.bottom, 0])
```
```html
<svg {width} {height}>
        <g transform="translate({margin.left}, {margin.top})">
            {#each sortedAsteroids as asteroid, index}
                <circle 
                    id={"asteroid-" + index}
                    cx={xScale(+asteroid.close_approach_data[0].miss_distance.lunar)} 
                    cy={yScale(+asteroid.close_approach_data[0].relative_velocity.kilometers_per_second)} 
                    r={10} 
                    fill={asteroid.is_potentially_hazardous_asteroid ? 'red' : '#2f2f2f'}
                />
            {/each}
        </g>
    </svg>    
```
</details>

---

### Version 1.1 (28-10-2024)
- **Changed visualisation**: 
  - Asteroids are now placed in a circular path around the earth (center)
  - Diameter of circles now correlated to neo's estimated diameter
- **Animation of the asteroids**:
  - Circles move around the center of the visualisation
  - Each circle has a different speed, which is based on the relative velocity of the neo's
- Made an SVG of the earth to act as the center of the visualisation
<img src="https://github.com/user-attachments/assets/e53fec74-4bd5-437e-8733-2f32da1fca25" alt="Screenshot 2024-10-28 170132" width="500"/>

---

### Version 1.2 (31-10-2024)
- **Dynamic date variables**:
  - Set date properties to be based on current time:
    ```javascript
    // Get the date of the last 7 days (minus today)
    let date = {
        end: new Date(Date.now() - 1 * 24 * 60 * 60 * 1000 ).toISOString().split('T')[0],
        start: new Date(Date.now() - 8 * 24 * 60 * 60 * 1000).toISOString().split('T')[0]
    } 
    console.log(date)
    ```
 
---

### Version 1.3 (05-11-2024)
- **IntersectionObserver Animation Concept:**
  - I tried to make a dynamic animation that happens when you scroll past a text element marked .dangerous asteroid. However, in the end, I did not go through with this animation because I felt it was unnecessary to remove most of the asteroids, leaving an almost empty visualisation behind.
  ```javascript
        // Set up the intersection observer for the '.dangerous-asteroid' element
        dangerousAsteroidElement = document.querySelector('.dangerous-asteroid')
        dangerousAsteroidObserver = new IntersectionObserver((entries) => {
            entries.forEach((entry) => {
                if (entry.isIntersecting) {
                    // Fade out the asteroids that are not potentially hazardous
                    console.log('Dangerous asteroid is in view')
                    
                    fadeOutNonHazardousAsteroids()
                } else {
                    // Fade back in the non-hazardous asteroids
                    fadeInNonHazardousAsteroids()
                }
            }, { 
                rootMargin: '-50% 0px',
                threshold: 0.5 
            })
        })
        dangerousAsteroidObserver.observe(dangerousAsteroidElement)
        return () => {
            dangerousAsteroidObserver.unobserve(dangerousAsteroidElement)
            cancelAnimationFrame(requestId)
        } 
  ```
  - Animation functions:
  ```javascript
  const fadeOutNonHazardousAsteroids = () => {
    d3.selectAll('.asteroid')
        .filter(function() {
            return this.getAttribute('data-hazardous') === "false"
        })
        .transition()
        .duration(1000)
        .attr('opacity', 0)
        .attr('transform', 'scale(0)')
  }
  const fadeInNonHazardousAsteroids = () => {
    d3.selectAll('.asteroid')
        .filter(function() {
            return this.getAttribute('data-hazardous') === "false"
        })
        .transition()
        .duration(1000)
        .attr('opacity', 1)
        .attr('transform', 'scale(1)')
  }
  ```

### Version 1.4 (11-11-2024)
- **Changed asteroids component from Svelte to D3:
  - Before, I used a Svelte {#each ...} block to render the asteroid component for each asteroid in the array, but it was better to just render the asteroids using d3... and so I made the following code:
  ```javascript
  d3.select(asteroidGroup)
      .selectAll('circle')
      .data(asteroidData)
      .join('circle') // Handle enter, update, and exit
      .attr('cx', d => calculateCoordinates(d.orbitalRadius, d.angle).x)
       .attr('cy', d => calculateCoordinates(d.orbitalRadius, d.angle).y)
      .attr('r', d => d.clampedRadius)
       .attr('fill', d =>
          d.is_potentially_hazardous_asteroid ? '#CC4243' : '#DDDCDD'
      )
      .attr('opacity', d => d.magnetude)
      .attr('stroke', d => (d.isClamped ? 'orange' : 'none'))
      .attr('stroke-width', d => (d.isClamped ? 2 : 0))
      .attr('class', 'asteroid')
      .attr('data-hazardous', d => d.is_potentially_hazardous_asteroid);
  ```
  - But the animation I had previously made for rotating the asteroids around the earth didn't work so I had to fix it and the code became like this:
  ```javascript
    const animateAsteroids = () => {
        const asteroids = d3.select(asteroidGroup)
            .selectAll('circle')
            .data(asteroidData)

        // Update existing and add new asteroids
        asteroids.join('circle')
            // Static properties
            .attr('r', d => d.clampedRadius)
            .attr('fill', d => d.is_potentially_hazardous_asteroid 
                ? '#CC4243' 
                : '#DDDCDD'
            )
            .attr('opacity', d => d.magnitude)
            .attr('stroke', d => d.isClamped 
                ? 'orange' 
                : 'none'
            )
            .attr('stroke-width', d => d.isClamped ? 2 : 0)
            .attr('class', 'asteroid')
            .attr('data-hazardous', d => d.is_potentially_hazardous_asteroid)
            // Animate position
            .transition()
            .duration(animationTransition)
            .ease(d3.easeLinear)
            .attr('cx', d => calculateCoordinates(d.orbitalRadius, d.angle).x)
            .attr('cy', d => calculateCoordinates(d.orbitalRadius, d.angle).y)
    }

    // Initialize animation on component mount
    onMount(() => {
        if (asteroidData.length > 0) {
            animateAsteroids()
        }
    })

    // Trigger animation when asteroid data changes
    $: if (asteroidData.length > 0) {
        animateAsteroids()
    }
  ```

---

### Version 1.5 (16-11-2024)
- **Optimised Fetching**:
  - In order to fetch a large enough dataset to work with, I have to fetch 4 weeks worth of data 1 week at a time. This costs a lot of time doing it subsequently (one by one), so I searched for an optimisation and found parallel fetching using the Promise.all() method.

#### Using this new method halved the load time of page:
```javascript
// Fetch all asteroids data in parallel
const allAsteroidsData = await Promise.all(
    dateRanges.map(range => fetchNeo(range.start, range.end))
)
```

---

### Version 1.6 (21-11-2024)
- **Normalised animation speed**
  - Before this change, the animation speed would be different depending on your device. Now I have added a throttle to make sure the animation speed doesn't go over 60fps:
  ```javascript
    /*******************************
             Animation Logic
    ********************************/
    let requestId
    const animateAsteroids = () => {
        asteroidData = asteroidData.map(asteroid => ({
            ...asteroid,
            angle: (asteroid.angle + asteroid.angularVelocity) % (2 * Math.PI),
        }))
        // Throttle animation to 60fps
        setTimeout(() => {
            requestId = requestAnimationFrame(animateAsteroids)
        }, 1000 / 60)
    }
  ```

---

### Version 1.7 (23-11-2024)
- **Peer Feedback**: I had a peer feedback session and these are the points that I changed:
  - Add interaction when scrolling, such as highlighting parts of the visualisation that are relevant
  - Add interaction to the legend item, when clicked it should scroll to the topic that its about
  - Make it more clear that there isn't a definitive conclusion to the visualisation
  - Add more comments in the code regarding where the function will be ran or where it gets it data from

---

### Version 1.8 (27-11-2024)
- **Changed asteroid animation logic**
  - In order to make the other animations, fading and scaling asteroids, work I had to change the animation logic. Now instead of setting the cx and cy of the asteroids, i use the attrTween function to animate the asteroids along a pre-calculated path:
  ```javascript
  const animateAsteroids = () => {
    d3.select('.asteroid-group')
        .selectAll('circle')
        .data(asteroidData)
        .join('circle')
        // Set static attributes
        .attr('class', 'asteroid')
        .attr('r', d => d.clampedRadius)
        .attr('fill', d => d.is_potentially_hazardous_asteroid 
            ? '#CC4243' 
            : '#DDDCDD'
        )
        .attr('opacity', d => d.magnitude)
        .attr('stroke', d => d.isClamped 
            ? 'orange' 
            : 'none'
        )
        .attr('stroke-width', d => d.isClamped 
            ? 2 
            : 0
        )
        // Animate orbital motion
        .each(function (d) {
            const animateOrbit = () => {
                d3.select(this)
                    .transition('animate-orbit')
                    .duration(d.duration)
                    .ease(d3.easeLinear)
                    .attrTween('transform', () => {
                        const orbitalRadius = d.orbitalRadius
                        return progress => { // Progress is from 0 to 1
                            const angle = progress * 2 * Math.PI
                            const x = orbitalRadius * Math.cos(angle)
                            const y = orbitalRadius * Math.sin(angle)
                            return `translate(${x},${y})`
                        }
                    })
                    .on('end', animateOrbit) // Repeat animation
            }

            animateOrbit()
        })
  }
  ```