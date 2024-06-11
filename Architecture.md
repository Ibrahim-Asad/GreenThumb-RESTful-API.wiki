# Architecture

## Overview

GreenThumb is built using a layered architecture, which includes the following layers:
- **Presentation Layer**: Handles HTTP requests and responses.
- **Service Layer**: Contains the business logic of the application.
- **Data Access Layer**: Manages data access and persistence.

## Diagrams

### High-Level Architecture
<div class="code-container">
<pre id="code-to-copy">
+---src
|   +---main
|   |   +---java
|   |   |   +---com
|   |   |   |   \---greenthumb
|   |   |   |       +---config
|   |   |   |       +---controller
|   |   |   |       |   \---external_api
|   |   |   |       +---exception
|   |   |   |       +---model
|   |   |   |       |   +---dto
|   |   |   |       |   +---entity
|   |   |   |       |   \---mapper
|   |   |   |       +---repository
|   |   |   |       +---security
|   |   |   |       |   +---config
|   |   |   |       |   +---controller
|   |   |   |       |   +---model
|   |   |   |       |   |   +---dto
|   |   |   |       |   |   +---entity
|   |   |   |       |   |   \---mapper
|   |   |   |       |   +---repository
|   |   |   |       |   \---service
|   |   |   |       |       \---impl
|   |   |   |       \---service
|   |   |   |           +---external_api
|   |   |   |           \---impl
|   |   |   \---db
|   |   |       \---migration
|   |   \---resources
|   |       +---db
|   |       |   \---migration
|   |       +---static
|   |       \---templates
</pre>
<button class="copy-button" onclick="copyToClipboard()"></button>
</div>



### Database Schema
![image](https://github.com/Ibrahim-Asad/GreenThumb-RESTful-API/assets/145121314/3bf1a251-3e26-4538-8973-943accb814bd)