# Teensy PHP

Teensy PHP is a minimalistic web framework for rapidly creating REST APIs.

### Getting Started

- [Installation](ch00_installation)
- [Configure Laravel Valet or Laravel Herd](ch01_configure_laravel_valet)
- [Configure Apache](ch01_configure_apache)
- [Configure NGINX](ch01_configure_nginx)
- [Defining routes](ch02_routing)
- [Handling requests and responses](ch03_controllers)
- [Using middleware](ch04_middleware)
- [Reusing code with templates](ch05_templating)
- [Error Handling](ch06_error_handling)
- [Exit Early](ch07_exit_early)
- [Config](ch09_config)
- [Databases](ch10_databases)
- [Entities](ch11_entities)
- [Exceptions](ch12_exceptions)
- [Logging](ch13_logging)

### Background

This project was an exploration of Object Oriented Programming vs Procedural / Structure Programming. At the time autoloading only worked for classes. I asked the question "What if functions were first class like they are in JS/Haskel?". At the time, classes seem to take up more overhead eg. more memory and cpu time. However, functions didn't seem to have this penalty. This was partly to do with how the autoloader worked. I also with dealing with wanting to change how projects that were OO worked. I didn't like facades. I liked having simple functions that i could replace with my own implementations. TeensyPHP explored what it would be like to just use functions. however, as it grew, I needed to manage database connections. So i introduced entities, a environment config manager and a database manager. 

Everything in TeensyPHP is completely replaceable!
