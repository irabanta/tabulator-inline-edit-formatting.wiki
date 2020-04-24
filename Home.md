#Welcome to the tabulator-inline-edit-formatting

I was implementing inline editing in Tabulator from tabulator.info. It was great component with capability of inline editing in the grid rows and cells. But users were lost and not aware that they are editable. Here I am demonstrating the customization we can do to bring up our look and feels like dropdown, select, checkbox, textbox, etc. In the source code, I am providing a custom formatter typescript code file that helps achive the below illustration.

![Expected inline editing UX in tabulator](https://github.com/irabanta/tabulator-inline-edit-formatting/blob/master/tabulator-inline-edit-formatting-1.png)
You can make modifications as per your need.

Inside the folder src\app\tabulator, you will find the reusable component for tabulator implementation. This will simplify the initialization of tabulator tables every time you need a grid. Some of the attributes are provided which are directly consumed in the tabulator initialization. You can add more options as you need through input parameters.
Inside this folder, "formatter.service.ts" file is provided which implements custom functions to render editor controls in the grid cells. They are consumed from tabulator column configurations.

Example implementation is provided in folder "src\app\tabulator-example".