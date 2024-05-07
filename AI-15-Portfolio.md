1. Open your index.js file, starting below the code from the previous lesson, use the Fetch API to create a "GET" request to https://api.github.com/users/{GITHUB_USERNAME}/repos where {GITHUB_USERNAME} is your username for your GitHub account
1. Chain a then method to your fetch call and pass it a function that returns the response JSON data
1. Chain another then method and pass it a callback function to parse the response and store it in a variable named repositories
1. Console.log the value of repositories to better see the data returned from your API fetch
1. Chain a catch() function to your fetch call to handle errors from the server so the user would know what happened if your Projects section was empty.
1. Create a variable named 'projectSection' that uses "DOM Selection" to select the projects section by id
1. Create a variable named 'projectList' that uses "DOM Selection" to query the projectSection (instead of the entire document) and select the
list element
1. Create a for loop to iterate over your repositories Array, starting at index 0. Inside the loop, create a variable named 'project' to make a new list item (li) element. On the next line, set the inner text of your project variable to the current Array element's name property. On the next line, append the project element to the projectList element.