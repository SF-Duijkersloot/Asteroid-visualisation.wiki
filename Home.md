# 🏡 Home (+ instructions)

Welcome to the Wiki for my **Asteroid Visualisation**!

This is the central hub for everything related to the project, including research, code progression, technical insights, and personal notes. Use the sidebar to navigate through the sections and dive into the details.

---

## What's Here?

- **Research & Concepting**: Explore the ideas and technical investigations that shaped the project.
- **Practice Assignments**: A collection of exercises and explorations around SVG, D3.js, and more.
- **Personal Notes**: Track progress and reflections.

---

## Installation

Follow these steps to get started:

- ### 1. Clone the Repository
```bash
git clone https://github.com/SF-Duijkersloot/Asteroid-visualisation.git
```

- ### 2. Navigate to project folder
```bash
cd <project-folder>
```

- ### 3. Obtain NASA API Key
  - The project relies on NASA's API. To get your API key:

    Go to [NASA API Portal](https://api.nasa.gov/) and click on generate API key.

- ### 4. Install Dependencies
```bash
npm install

```

- ### 5. Set Up the Environment Variable
Create a .env file in the root of the project and add the following line, replacing your_api_key_here with the key you obtained:
```
VITE_NASA_API_KEY=your_api_key_here
```

- ### 6. Run the Project Locally
```bash
npm run dev
```