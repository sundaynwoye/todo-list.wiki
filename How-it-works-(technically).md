Our todo-list-app is an application using MVC architecture.

MVC stands for MODEL - VIEW - CONTROLLER.

MODEL, VIEW and CONTROLLER are three different entities separate from each other.

MODEL and VIEW never interacts together. They can do it only through CONTROLLER. MODEL and VIEW can interact only with CONTROLLER. CONTROLLER is only one entity which can interact with MODEL and VIEW and it acts like connection between them.

MODEL
Model is responsible for managing the data of the application. It receives user input from the controller. He is responsible for CRUD (create, read, update and delete) operations. Our model is using local storage to save our todos.

VIEW
View is a presentation of the model in a particular format - in our case displaying All, Active or Completed todos (route). It also let user to interact with displayed data.

CONTROLLER
Controller responds to the user input from View and performs interactions with Model. It also reading data from Model and passing it to the view.

By using MVC architecture our application works like Single Page Application (SPA) - that means user can interact with todos without reloading webpage.