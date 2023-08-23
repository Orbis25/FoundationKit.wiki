# Helpers 

Helpers from library

# NotifyHelper

Contains the helper or extensions for render Sweetalert2 in html view;

`methods`

* `RenderAlerts`: Read a sweetAlert2 alert Incoming in a TempData['Notification']

Usage example:

```html

@{
    ViewData["Title"] = "Home Page";
}

<div class="text-center">
    <h1 class="display-4">Welcome</h1>
    <p>Learn about <a href="https://docs.microsoft.com/aspnet/core">building Web apps with ASP.NET Core</a>.</p>
</div>


@Html.RenderAlerts(TempData);

```