This page documents my learning journey and code improvements. Each week, I'll track new concepts, tools, or skills I've gained and improvements I've made to what I already know.

## 🗓️ Week 1

### 🚀 New Things Learned
- **Markdown**: Practiced Markdown syntax for writing documentation, especially learned new things related to styling (such as sidebars, footers etc.)
- **Array Functions**: Learned about map, filter and reduce. While I already knew map and filter, reduce was something new I learned

<br>

## 🗓️ Week 2

### 🚀 New Things Learned
- **Svelte**: Learned the basics of what svelte is and how it can be used. 
- **D3**: Learned the basics of what D3 is

<br>

## 🗓️ Week 3 (Fall Break)

### 🚀 New Things Learned
- **Svelte**: In my downtime, I further experimented with svelte and how it actually works. I made a boilerplate for my project and started working with some components and routes.
- **D3**: I tried to make a scatterplot using d3 and svelte and managed to make it work (with a few defects :]).
- **Reactive Statements**: I've been introduced to reactive statements from svelte ($:) and now I have used it in my projects. One thing I learned was that in order to destucture my object with the reactive statement I needed to wrap it in parentheses "()"
- **Date handling**: I learned to use the .toISOString() function in order to convert any time related object into the correct ISO 8601 time format, which I needed for my API.

<br>

## 🗓️ Week 4

### 🚀 New Things Learned
- **D3 clamping**: While working on my code I encountered a massive asteroid, way too big to visualize on the page among the other smaller sized ones. So I had to clamp these enormous asteroids, at first I capped the value just using regular js, but I was told I could also use the d3 scalelinear clamp(true) function. Now the large asteroids don't intervene with the visualisation

<br>

## 🗓️ Week 5

### 🚀 New Things Learned
- **Data flow**: I learned that it is best practice to make the data flow of your site like this: 
  - Async fetch data
  - Show UI elements
  - Load in chart with the data 

<br>

## 🗓️ Week 6

### 🚀 New Things Learned
- **intersectionObserver**: I improved my knowledge on intersectionObservers and how to properly set the rootMargin so that the "trigger point" is in the middle of the viewport.