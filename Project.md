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

#### Web Developments
Laravel: Framework PHP mã nguồn mở, giúp phát triển các ứng dụng web nhanh chóng và hiệu quả, với cấu trúc MVC và nhiều tính năng tiện ích như routing, Eloquent ORM, và blade templating.

Aiven: Nền tảng dịch vụ đám mây cung cấp các cơ sở dữ liệu và dịch vụ nguồn mở (như PostgreSQL, Kafka, Redis) dưới dạng dịch vụ được quản lý hoàn toàn, giúp đơn giản hóa việc triển khai và quản lý.

SSO (Single Sign-On): Cơ chế xác thực cho phép người dùng đăng nhập một lần và truy cập nhiều ứng dụng mà không cần phải đăng nhập lại, tăng cường bảo mật và trải nghiệm người dùng.

Bootstrap: Framework CSS mã nguồn mở, giúp thiết kế giao diện web đáp ứng nhanh chóng và dễ dàng với các thành phần UI được xây dựng sẵn, như nút, biểu mẫu, và lưới hệ thống.

Postman: Công cụ API phổ biến dùng để phát triển, kiểm thử, và quản lý API, cho phép gửi yêu cầu HTTP, kiểm tra phản hồi, và tạo bộ sưu tập API để tự động hóa kiểm thử.

Heroku: Nền tảng dịch vụ đám mây (PaaS) cho phép các nhà phát triển triển khai, quản lý và mở rộng các ứng dụng mà không cần quản lý hạ tầng, hỗ trợ nhiều ngôn ngữ lập trình như Node.js, Ruby, Python.

SMTP (Simple Mail Transfer Protocol): Giao thức chuẩn để gửi email qua Internet, được sử dụng rộng rãi trong các ứng dụng để gửi email từ máy chủ đến người nhận.

XAMPP: Gói phần mềm mã nguồn mở bao gồm Apache, MySQL, PHP, và Perl, dùng để thiết lập môi trường phát triển web cục bộ trên máy tính, giúp dễ dàng phát triển và kiểm thử ứng dụng web.

#### Web Deployment
Deploy website on Heroku
Link (URL) project on Heroku
Note: Submit major assignments:

Report (Report, deployment link)
Slides
Source codes (before deployment)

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
