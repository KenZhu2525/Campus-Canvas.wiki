# Project Name Wiki

## Table of Contents

1. [What is Campus Canvas?](#Introduction)
   - [Architecture of the app](#full-stack-diagram)
   - [Cloud Functions](#cloud-functions)
2. [What is Campus Canvas for?](#what-is-campus-canvas-for)
3. [Contributing](#contributing)
   - [Frontend](#frontend)
   - [Backend](#backend)
   - [How to Contribute](#how-to-contribute)
   - [Code Style Guidelines](#code-style-guidelines)
4. [Issues](#issues)
5. [Roadmap](#roadmap)
6. [License](#license)

## 1. What is Campus Canvas? <a name="Introduction"></a>

### Full Stack Diagram <a name="full-stack-diagram"></a?

123

### Cloud Function <a name="cloud-function"></a>

The cloud function handles representing the users location on the front end. Due to Thunkable's webviewer being the only way to incorporate zooming and scrolling, an HTML page was required. This was originally handled through just displaying the image on the firebase, but the user location wasn't displayed. Thats where the cloud function comes in. The cloud function takes in two variables, the users X and Y, downloads the image, finds the location on the grid where that is, places a hollow square on the coordinates, and then displays the final image in HTML. 

For a more technical breakdown of how this works, the cloud function first takes in the X and Y through query string parameters. This does mean that you can take the cloud function and put and X and Y on there and a square will be drawn there. Although, for our sake, it didn't really matter. The cloud function then downloads the image locally through the firebase bucket. We then adjust the X and Y by the pixel size, given that one "canvas pixel" is represented as 5 pixels across and down, we multiply our X and Y by 5. This adjustment then finds our location perfectly. We follow this up with using the canvas draw function in JS, and load the image as an HTML page.


## 2. What is Campus Canvas for? <a name="getting-started"></a>

Campus Canvas is designed for:

* School Campuses that lack on campus entertainment.
* A long term event for student to engage and potentially build new communities on campus.
* 

## 3. Contributing <a name="contributing"></a>

How to Contribute <a name="how-to-contribute"></a>

Our project uses Thunkable to build the app's frontend

### Frontend <a name="frontend"></a>
1. Download the files from src/thunkableapp
2. Use [thunkd](https://github.com/SupurCalvinHiggins/thunkd/tree/main) to push the files to a new/exising Thunkable project. For more detailed instruction on push/pull projects to and from thunkd, refer to the thunkd's repository

### Backend <a name="backend"></a>
1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and commit them.
4. Submit a pull request with a clear description of your changes.

Code Style Guidelines <a name="code-style-guidelines"></a>

We follow the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html).

## 4. Issues <a name="issues"></a>

To report an issue or request a feature, please follow these guidelines:
1. Go to the Issues tab on this repository.
2. Click on "New Issue."
3. Provide a clear and descriptive title.
4. Describe the issue or feature request in detail.
5. Include relevant information, such as operating system, browser version, or project version.

## 5. Version History <a name="version-history"></a>

## 6. License <a name="license"></a>

This project is licensed under the [LICENSE_NAME](LICENSE) - see the [LICENSE.md](LICENSE.md) file for details.
