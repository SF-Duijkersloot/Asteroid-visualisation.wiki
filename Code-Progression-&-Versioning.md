This page serves as a log to track the progression of my code and versions throughout the project. Here, I'll document key updates, changes, and milestones to ensure clear visibility of the development process.

## 🗓️ Version History

### Version 1.0.0 (27-10-2024)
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

### Version 1.1.0 (28-10-2024)
- **Changed visualisation**: 
  - Asteroids are now placed in a circular path around the earth (center)
  - Diameter of circles now correlated to neo's estimated diameter
- **Animation of the asteroids**:
  - Circles move around the center of the visualisation
  - Each circle has a different speed, which is based on the relative velocity of the neo's
- Made an SVG of the earth to act as the center of the visualisation
<img src="https://github.com/user-attachments/assets/e53fec74-4bd5-437e-8733-2f32da1fca25" alt="Screenshot 2024-10-28 170132" width="500"/>

