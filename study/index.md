# Storing data in component class

1. add dummy users
2. all the variable we are defining in class are available in template of component, That is core feature of angular.

# Outputting Dynamic content with string interpolation

1. `{{}}` We render dynamic value using this syntax. In class variable must be public in order to access in template.

# Property Binding & Outputting computed values

1. `  <img [src]="selectedUser.avatar" [alt]="selectedUser.name" />` We can do it like this, This is known as Property Binding.

# Using Getters for computed values

1. We don't do complex computation in template file, So we can create getter method inside the class.

`  get imagePath() {
    return '/assets/users' + this.selectedUser.avatar;
  }
 `

# Listening to events and event binding

1. () we define event listener in circle brackets, We define the methods in class. For example: `(click)`
2. Note:  We have to call this method explicitly. This is different from react.

# Managing State and changing data

1. We just have change the value of variable to trigger rendering in angular

# A look behind the scenes of Angular's change detection mechanism.

1. Angular internally use zone.js which is responsible for magically updating the UI. 