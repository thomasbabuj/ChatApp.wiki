Notes:

The function signature of **func(w http.ResponseWriter, r *http.Request)** is a common way of handling HTTP
requests throughout the Go standard library.

**Templates** allow us to blend generic text with specific text, for instance, injecting a
user's name into a welcome message.

Go standard library has two main template packages.  text/template and html/template

Compiling a template is a process by which the source template is interpreted and prepared for blending with various data, which must happen before a template can be used but only needs to happen once.

