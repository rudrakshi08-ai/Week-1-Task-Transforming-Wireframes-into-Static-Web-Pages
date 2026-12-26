# Week 1 Report: Wireframe to Static Web Page

## 1. Objective

The main aim of this task was to create a simple and responsive website using HTML and CSS based on a given wireframe. I focused on creating a clean layout that works properly on both desktop and mobile screens.

## 2. HTML Structure

I divided the webpage into different sections to make the code simple and easy to understand.

- **Header and Navigation:** Added a logo on the left side and navigation links on the right side.
- **Hero Section:** Added a main heading, a short description, and a button to make the page attractive.
- **Features Section:** Created three cards to display different features.
- **About Section:** Added information about the website along with a sidebar.
- **Contact Section:** Created a simple contact form for users.
- **Footer:** Added a copyright message at the bottom of the page.

I used semantic HTML tags like `header`, `nav`, `main`, `section`, `article`, `aside`, and `footer` to organize the webpage properly.

## 3. Design and CSS

I used CSS to make the webpage look simple, clean, and attractive.

The design includes:
- Dark grey color for the header and footer.
- Blue color for the hero section and headings.
- Light grey background for the webpage.
- White background for the feature cards.
- Arial font to make the content easy to read.

I also used CSS Flexbox to arrange the navigation bar, feature cards, and About section. A common container was used to keep the content properly aligned.

## 4. Responsive Design

I made the webpage responsive so that it can adjust to different screen sizes.

I used a media query with a maximum width of 768px to make the following changes:

- Navigation links move below the logo on smaller screens.
- The hero heading size becomes smaller.
- The three feature cards are arranged vertically.
- The About section and sidebar are displayed one below the other.

This helps the website look neat on mobile phones and tablets.

## 5. Challenges Faced and Solutions

While creating the webpage, I faced a few challenges:

**Challenge 1: Making all three feature cards equal in size.**

Solution: I used CSS Flexbox and the `flex: 1` property to give all cards equal space.

**Challenge 2: Managing padding and box sizes.**

Solution: I used `box-sizing: border-box` so that padding and borders do not affect the overall width of the elements unexpectedly.

**Challenge 3: Adjusting the layout for mobile screens.**

Solution: I used media queries and changed the layout from horizontal to vertical using `flex-direction: column`.

## 6. How to Run the Project

To run this project, follow these simple steps:

1. Keep both `index.html` and `style.css` in the same folder.
2. Open the project folder in Visual Studio Code.
3. Open the `index.html` file in a web browser.
4. Resize the browser window to check how the website looks on different screen sizes.

## 7. Learning Outcome

Through this task, I learned how to convert a wireframe into a working webpage using HTML and CSS. I also understood how to use semantic HTML elements, CSS Flexbox, and media queries to create a responsive website.

This task helped me improve my basic web development skills and gave me more confidence in creating simple webpages.