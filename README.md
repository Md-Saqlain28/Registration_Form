# Online Registration Form

A Web Technology lab demo using PHP, HTML, CSS, and JavaScript. The form validates submitted data and returns a formatted summary in the browser. It does not store or email submissions. Use sample details only.

## Run locally
With PHP 8.1 or later installed, run `php -S localhost:8000`, then open `http://localhost:8000`.

## Deploy on Render
The root `render.yaml` and Dockerfile define a free Docker web service. Import this repository into Render as a Blueprint and deploy. Free Render web services can sleep after inactivity and may take about a minute to wake.

## What PHP does
PHP runs on the server. When the form is submitted, `index.php` receives the POST request, checks required fields and formats, escapes the values for safe HTML output, and returns an application summary page. The browser displays that response. PHP is not a database; this demo does not save the submitted values.

## Why Docker is included
The Dockerfile packages PHP 8.3 and the app into a repeatable runtime image. Render can build and run that image without PHP being installed on the developer's computer. The app listens on Render's `PORT` setting. For a classroom demo this uses PHP's built-in server; a production service would normally use a production web server and additional protections.
