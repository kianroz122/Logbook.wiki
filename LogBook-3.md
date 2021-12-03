# ASP.Net Web Applications
## Task 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

You add scaffolding to your project when you want to quickly add code that interacts with data models. Using scaffolding can reduce the amount of time to develop standard data operations in your project.

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-5.0#overposting)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [(https://github.com/kianroz122/Logbook/blob/main/Images/RazorContosoRelated.png)]

## Task 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

an attack on a website that involves some sort of model binding to a request, its used to set values on a server that a developer did not expect to be set. there are multiple ways to prevent it a recommended approach is using a base class, Where you have common properties like this, an obvious choice would be to make one of the models inherit from the other This approach keeps your models safe from mass assignment attacks by using different models for model binding and for View generation.

## Task 4 (20 marks) – Sort, Filter, Paging and Group

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

(https://github.com/BNU-550/asp-razor-contoso-kianroz122) [INSERT SCREENSHOTS HERE]
(https://github.com/kianroz122/Logbook/blob/main/Images/RazorContosoSearch.png)
(https://github.com/kianroz122/Logbook/blob/main/Images/RazorContosoSortCode.png)
(https://github.com/kianroz122/Logbook/blob/main/Images/RazorContosoSortSite.png)
(https://github.com/kianroz122/Logbook/blob/main/Images/RazorContosoPagingCode.png)
