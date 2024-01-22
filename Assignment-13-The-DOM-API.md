### Get organized and write some code!
- [ ] In your GitHub repository, if you have not yet merged your pull request from last week, merge your open lesson-12 pull request by going to the "Pull Requests" tab of your repository. Click on your open pull request, then click on the green 'Merge Pull Request" and confirm the merge. This will update your main branch with the work you did on your lesson-12 branch.
- [ ] Open your code editor and, in the terminal, make sure you're on your main branch. If you're still on your lesson-12 branch, you can switch to your main branch by using the git command `git checkout main`.
- [ ] Update your local main branch to include your lesson-12 work by pulling your changes from your GitHub repository main. Use the following git command in your terminal to do this: `git pull origin main`
- [ ] Still in your terminal, create a new local branch to keep track of just the work you'll do for this assignment by running `git checkout -b lesson-13` in the terminal. Doing this also copies the lesson-12 work you merged to main and pulled to your local machine so now all your branches should be identical on your local machine.

### Assignment: Task List / Deliverables

#### Create a JavaScript file
- [ ] Create a folder called `js` at the same level as your index.html, readme.md, and your css folder.
- [ ] Inside the js folder, create a JavaScript file called `index.js`
- [ ] Open your `index.html` file
- [ ] Before the closing `</body>` tag, insert a `<script>` element with a `src` attribute that specifies the relative path to your JavaScript file (i.e. `js/index.js`)
- [ ] Save and open the index.html in your browser so you can check your changes to your html page as you build the js code below

#### Add a Footer Element
- [ ] In your index.js file, using DOM manipulation, add a 'footer' child element to your index.html.  Be careful on this step, as different DOM methods (append, appendChild, lasChild, etc.) have different placements.
- [ ] Remember that you can store the elements in variables to reference the variables and call methods on them easier. 

#### Insert Copyright Text in Footer
- [ ] Open your `index.js` file
- [ ] Create a new date object and store it in a variable named `today`
  - hint: `new Date()` constructor
- [ ] Retrieve the current year from your date object and store it in a variable named `thisYear`
  - hint: `getFullYear` method
- [ ] Using "DOM Selection", select the `<footer>` element from the DOM and store it in a variable named `footer`
  - hint: `querySelector` method
- [ ] Create a new paragraph (`p`) element and store it in a variable named `copyright`
  - hint: `createElement` method
- [ ] Set the inner HTML of your `copyright` element to display your name and the current year
  - hint: use `thisYear` variable from earlier
- [ ] Using "DOM Manipulation", append the `copyright` element to the footer
  - hint: `appendChild` method
- [ ] Save and refresh your browser
  - You should see the text "Your Name 2021" at the bottom of the page

#### Add to your Skills Section
- [ ] Open your `index.html` file
- [ ] Above the "Connect" section, add a new `<section>` element with an `id` attribute of value "skills"
- [ ] Inside the new section, add a `<h2>` element that says "Skills"
- [ ] After the `<h2>` element, add an empty unordered list (`<ul>`) element
- [ ] Save and refresh your browser
  - You should see the new "Skills" heading

#### Create List of Skills
- [ ] Open your `index.js` file
- [ ] List your technical skills by creating an Array of String values and store it in a variable named `skills`
- [ ] Using "DOM Selection", select the #skills section by id and store it in a variable named `skillsSection`
  - hint: `querySelector` or `getElementById` method
- [ ] Using "DOM Selection", query the `skillsSection` (instead of the entire `document`) to find the `<ul>` element and store it in a variable named `skillsList`
- [ ] Create a `for` loop to iterate over your `skills` Array, starting at index 0
- [ ] Inside the loop, create a new list item (`li`) element and store it in a variable named `skill`
  - hint: `createElement` method
- [ ] On the next line, set the inner text of your `skill` variable to the value of the current Array element
  - hint: access the Array element using bracket notation
- [ ] On the next line, append the `skill` element to the `skillsList` element
  - hint: `appendChild` method
- Save and refresh your browser
  - You should see your list of skills beneath the "Skills" heading

### Backup to the cloud
Once you've made the above changes to your html file, follow the below instructions to push a copy from your local machine like you did at the end of last assignment. Make sure your code gets copied to GitHub by adding changes to staging, committing the staged changes, and pushing them from your local machine to GitHub:

- [ ] Check the status of the changes you just made (creating a js folder and the index.js file within, linking the index.js to your html file) by running git status in your terminal
- [ ] Stage all your changes for commit by running `git add .` in your terminal
- [ ] Run `git status` again to see how things have changed. You should get a response indicating changes staged for commit.
- [ ] Create a commit message for reference. You can use a different message if you wish. Run `git commit -m "js added, created footer and skills"`
- [ ] Push these changes to your GitHub repository from your local computer by running `git push`

### Submit Assignment
Now let's make sure that lesson branch will be reviewed.

- [ ] Go to your GitHub repository page in your web browser now, and you should see a "lesson-13 has a recent push" notice with a green "Compare & pull request" button. Click that button
- [ ] Feel free to put notes to yourself or notes for your reviewer in the description (be sure you're including any questions to your reviewer in your assignment submission form though!) and click the green "Create pull request" button.
- [ ] Copy the address of your pull request page (should look like https://github.com/yourUsername/name-classname/pull/7) and paste it into your assignment submission form.

### What next?
- If you're on track with class, wait to get feedback and/or the email notice that your assignment review is complete before confirming and merging your pull request to the main branch.
- If you're behind or are working ahead:
  - if you're confident your work is accurate, merge your pull request and continue working through class.
  - if you're not sure about your work this week, schedule a 1:1 session with a mentor and review your work together before merging.