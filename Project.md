## Members

1. Vu Minhh Phong
2. Nguyen Duc Anh

## Topic
Topic 9. Building a website to introduce tours and book tours online
## Introduce

### Why
In today's modern age, the internet has become the primary source of information and services for searchers. For the travel industry, having an online presence is vital to reach a wider audience and stay competitive. By building a website to introduce tour packages and support online tour booking, tour organizations can:
* Reach a wider audience: An online platform that allows tour organizations to showcase their products to potential travelers across the globe, expanding their market beyond their borders. address.
* Enhanced benefits: Online tour booking system provides convenience for travelers who like to research and book tours at their discretion, anytime and anywhere without having to go office text or phone call.
* Increased efficiency: Automating the tour setup process through a website minimizes manual administrative tasks for tour organizers, optimizing operations and allowing them to focus on delivering Excellent customer service and enhanced travel experience.
* Collect feedback: Website is an analytics tool that allows functional organizations to collect valuable data about user actions, preferences and sample visits. This information can be used to adjust follow-up strategies, tailor optional tour packages to customer needs, and improve overall business performance.

### What
Building a tour introduction and online tour booking website is the job of creating an online platform to provide information about travel destinations, tour packages and allow customers to book tours quickly. Convenient way via the internet. This website will display detailed information about destinations, schedules, included services, prices and provide the ability to book tours online right on the website.

### How
#### 1. Analyze needs and target customers
* Conduct market research: Collect information about the travel market, travel trends, and behavior of potential customers.
* Identify target customers: Analyze common characteristics of target customers such as age, travel preferences and financial resources.
* Set goals: Determine specific goals for the website, including traffic, revenue and conversion rate goals.
#### 2. Website design and development
* Gather requirements: Identify functional requirements and users based on customer needs and market research.
* User interface (UI) design: Create preliminary user interface designs to ensure customer satisfaction.
* Website development: Use popular development technologies such as HTML, CSS, JavaScript and frameworks such as React or Angular to build websites.
#### 3. Search and integrate system tours
* Research available systems: Evaluate tour management systems and APIs that provide the ability to integrate online tour booking.
* System integration and selection: Choose the right systems and integrate them on site, ensuring feature setup works smoothly and safely.
#### 4. Online Marketing
* Content marketing: Create quality and engaging content to attract and retain customers. This can include blogging, writing tour descriptions, and sharing useful travel information.
#### 5. Testing and optimization
* Functional testing: Conduct full testing to ensure that every function on the website works correctly and smoothly.
* Collect feedback: Collect test user and customer feedback to evaluate their experience and collect feedback to improve the website.
* Optimal performance: Monitor website performance, including page load speed and conversion rate, and make necessary adjustments to improve performance.

### UML project

- Entity model diagram [Entity model](https://app.diagrams.net/#G1aycB_ICZ5spTGWvPHeyXakh26lZwChiH#%7B%22pageId%22%3A%22UW8uLToWk2TmGCTRfEwL%22%7D)
- UseCase diagram [UseCase](https://app.diagrams.net/#G1aycB_ICZ5spTGWvPHeyXakh26lZwChiH#%7B%22pageId%22%3A%22jEhu4R0sl7Ym2NLxA3Mh%22%7D)
- Activity diagram [Activity](https://app.diagrams.net/#G1aycB_ICZ5spTGWvPHeyXakh26lZwChiH#%7B%22pageId%22%3A%22CT_zwrTHj1BpMJcWZkTW%22%7D)
- Sequence diagram [Sequence](https://app.diagrams.net/#G1aycB_ICZ5spTGWvPHeyXakh26lZwChiH#%7B%22pageId%22%3A%22n1117ULwvE_Z6nBBALjo%22%7D)


### Database
#### NF1:
All domain values ​​of the columns present in the table (relation) contain only value elements (elements).
#### NF2:
+ IS NF1
+ Non-key attributes must have full functionality depending on the primary key
#### NF3:
+ It's NF2
+ Non-key attributes must directly depend on the primary key

![image](https://github.com/anhhducnguyen/travelEasyy/assets/124127169/0cfd7074-1402-4377-b8d0-98f66967dd8c)


### Analysis
Personal information (Entity), attributes, what fields (Fields, attributes)
Relationships between entities
Identify field keys of enforcement authorities
Specify domain values ​​for fields
Database normalization, 3NF
Use a database management system to build entities, attributes, and contacts

### Web Developments
1. Laravel: An open-source PHP framework that facilitates rapid and efficient web application development, featuring an MVC architecture and useful utilities such as routing, Eloquent ORM, and Blade templating.

2. Aiven: A cloud service platform offering managed open-source databases and services (such as PostgreSQL, Kafka, Redis), simplifying deployment and management processes.

3. SSO (Single Sign-On): An authentication mechanism allowing users to log in once and access multiple applications without needing to log in again, enhancing security and user experience.

4. Bootstrap: An open-source CSS framework that enables quick and easy responsive web design with pre-built UI components like buttons, forms, and grid systems.

5. Postman: A popular API tool used for developing, testing, and managing APIs, allowing HTTP request sending, response inspection, and API collection creation for automated testing.

6. Heroku: A cloud platform as a service (PaaS) that enables developers to deploy, manage, and scale applications without managing infrastructure, supporting multiple programming languages like Node.js, Ruby, Python.

7. SMTP (Simple Mail Transfer Protocol): A standard protocol for sending emails over the Internet, widely used in applications to send emails from a server to recipients.

8. XAMPP: An open-source software package including Apache, MySQL, PHP, and Perl, used to set up a local web development environment on a computer, facilitating easy development and testing of web applications.

### Web Deployment

##### Step 1. Prepare the environment

 1. Create a Heroku account

 2. Register an account on [Heroku](https://www.heroku.com/).
Install Heroku CLI:

 3. Download and install Heroku Command Line Interface (CLI) from Heroku CLI.
Install Git:

If you don't have it yet, install Git from [Git](https://git-scm.com/).

##### Step 2. Prepare the encoding source
 1. Create web application:

Create a web application in the language and framework of your choice (e.g. Node.js, Python, Ruby, Java, etc.).

 2. Create Procfile:

Create a file named Procfile in the project root directory to define how your application should be run. Example for a Node.js application:

``` bash
web: vendor/bin/heroku-php-apache2 public/
```
##### Step 3. Log in to Heroku and create the app

 1. Login to Heroku from CLI:

``` bash
heroku login
```

 2. Create a new application:

``` bash
heroku create your-app-name ( traveleasy )
```

##### Step 4. Push the source code to Heroku

 1. Check if you already have a Git repository:

``` bash
git status
```

 2. Add all files to Git and commit:

``` bash
git add .
git commit -m "Initial commit"
```

 3. Push source code to Heroku:

``` bash
git push heroku main
```

##### Step 5. Configure environment variables

![image](https://github.com/anhhducnguyen/travelEasyy/assets/124127169/c484c829-d07e-4c87-b5c1-0863c4939829)


##### Step 6. Run the application

 1. Open the application on Heroku:

``` bash
heroku open
```
