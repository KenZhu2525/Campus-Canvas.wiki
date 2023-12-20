# Project Name Wiki

## Table of Contents

1. [What is Campus Canvas?](#Introduction)
   - [Architecture of the app](#full-stack-diagram)
   - [Confirm Pixel](#confirm-pixel)
   - [Location Coordinates](#location-coordinates)
   - [Lockout timer](#lockout-timer)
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

### Full Stack Diagram <a name="full-stack-diagram"></a>

[123](https://arsalan.s-ul.eu/FSe9tJg8)

### Confirm pixel <a name="confirm-pixel"></a>

![](https://arsalan.s-ul.eu/6etHvefs)
The confirm pixel button is what calls the cloud function to place pixels on the screen. Clicking this button makes several things run in the app. First, when clicked, we call the lock out timer to make sure that the user cannot place another pixel. This is to prevent spamming and limiting users placing pixels. We then communicate with the firebase to add a pixel queue. The queue works with a first in first out method. So if a user places a pixel then another places in the same location a second later, the later user's pixel will show up and overwrite the first. The queue takes in info of X,Y, hour, and time. The hour and time is for later features such as showing when the pixel was placed. Other features could be writing a message on the pixel as well. We then recall the web viewer which hosts the canvas. We need to reload it to ensure the user is able to see the recent changes to the canvas.

### Location Coordinates <a name="location-coordinates></a>

![](https://arsalan.s-ul.eu/gf0sXLut)
Campus Canvas uses a unique algorithm to ensure accurate location that is not too expensive computational wise. In our original code, it involved checking your location every 5 seconds and would be very precise. This caused lots of unnecessary invocations as well as inaccurate location changes from the user. The new update simplified this process as well as prolonging the location updates. We decided to make the location numbers more simple as more precise numbers were redundant. The new algorithm would take an average of 5 locations that update every 30 seconds. If the average changed, the new location would be updated.
Another thing we had to implement was showing the map in real time. Showing the app in real time proved to have many complications. It was possible however through Thunkable the results were not ideal and was scrapped. Instead we opt for a new strategy for reloading the canvas. Every time a user placed a new pixel, the canvas would reload to show the user the new changes they have made. It also changes when the user's location changes.

### Lockout timer <a name="lockout-timer"></a>

![](https://arsalan.s-ul.eu/m92sEIGj)
For the lock out function we used a for loop for the countdown. The for loop can be adjusted to make the countdown shorter or longer. This function disables to the place pixel button. When it is disable, users cannot place a pixel. The place pixel button does not place a pixel. The confirm place pixel places one so we just needed to disable it. As the for loop updates, so does the text which shows the user the time left. It is stored locally, but with later additions, it will be stored on the cloud.

### Cloud Function <a name="cloud-function"></a>

![](https://arsalan.s-ul.eu/LM8pC9zS)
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
