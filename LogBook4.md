# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

1.a code hosting platform for version control and collaboration
2. 
Commit records change in the repository

pushing sends the recent commit history from local repository to GitHub

pull grabs any changes from GitHub repository and merges them into your local repository
3.making a copy of a specific repository into another location
4.instead of copying files from directory to directory git stores a branch as a reference to a commit
5.where a contributor asks a maintainer of a git repository to review code they want to merge into a project
6.issues let you track you work on GitHub

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

minimizing code and mark-up in your web page and script files it dramatically improves the speed of the site and the accessibility

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

bootstrap is a CSS framework directed at responsive, mobile-first front-end web development. it accelerates the creation of layouts by providing a great number of templates and ready made solutions. bootstrap grid system is based on a twelve column system.

## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

[INSERT ANSWER HERE]

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

the question mark means that the integer value is nullable known as a "boxed integer"

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm.
 the model is the centre of your application, the viewer and controller serve to connect the user with the data model
b) Where should your business logic predominantly reside (Models, Views, or Controllers)?
 the business logic should be placed in the model
c) Can you use C# code in your Views? (yes/no – and then explain)
 yes the view can contain HTML content and scripts which can be written in any .NET programming language
d) Explain the MVVM design pattern used by Razor Pages
 MVVM is a UI pattern that is often used in mobile apps, desktop apps, and in some client-side frameworks. It differs from MVC in that there is a bi-directional interaction between the view and the view model. The view model tells the view what to display, but the view can also trigger changes directly on the view model. It’s often used with two-way databinding where a view model is “bound” to a view.

[INSERT ANSWERS HERE]