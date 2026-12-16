# 1. Introduction

## 1.1 Purpose

The purpose of the software is to provide a centralized platform that lends an institution to manage their grades and the student's registration/enrollment. Normally the institutions use a general-purpose software that doesn't meet the criteria for a quick management, they rely on a software that can barely be modified, has less connection with third-party-services and also has a really bad maintenance service (usually the original developers use a programming language/framework that is really hard to modify, also they are no longer on the parent company so the modifications must wait long times).

This means we need to implement a new software for all those institutions that want to use an up-to-date program and modify it for new original implementations that can improve the experience for all the users (administratives, teachers, students, parents).

## 1.2 Document Conventions

This documents use a basic development vocabulary (such as "frameworks", "backend", "frontend"). Which can be understand with a simple search, and they'll be applied by the developers of the application. This document also guides the requirements going from the most important one to the least important one so the reader don't miss the general image. The document will try to use **bold style** for the critic concepts that the application must always meet. Finally, the document also uses a lot of parentheses "()" to clarify some concepts and provide examples so some ideas don't become misunderstood.

## 1.3 Intended Audience and Reading Suggestions

The intended audience to read this document is the development team, later on is intended to be read by professionals of the institution to match the requirements, ask for upgrades and get feedback on the platform (they'll should be capable of understand the document if know the basic concepts of the development world).

The document should be used by the team to:
1. Design and implement the application.
2. Test and evaluate the performance and design.
3. Provide the necessary information and decisions made to create the software.

## 1.4 Product Scope

This Grading Platform aims to simplify the internal procedures made on an institution, provide a better connection to 3rd-party-APIs, and improve the overall experience for all the users.

In order for the application be accesible on all electronic devices and have up-to-date data, it will be a web-based application, mobile responsive as posible and **secure**. This means the application won't work if:
- The hosting provider gets an outage (We recommend using AWS or Asure in order to match the outages with most of the global services).
- The user doesn't have internet access (If a desktop application is created it could save information with a banner that warns about the not up-to-date data).
- There is a security risk that will take time to be implemented.

The 3rd-party-APIs we plan to implement are:
- Telegram bot reminders and announcers.
- E-mail updates.
- A possible calendar connection.

## 1.5 References

Websites:
- Kotlin Documentation: https://kotlinlang.org/docs/home.html
- Spring Boot Documentation: https://docs.spring.io/spring-boot/index.html
- PostgreSQL Documentation: https://www.postgresql.org/docs/
- Angular Documentation: https://angular.dev/overview

# 2. Overall Description

## 2.1 Product Perspective

The Grading Platform System is intended to provide a seamless integration with 3rd-party-services and a easy management for all the data an institution has to manage.

This will provide some utilities to change a group of students of a course, promote them, update it's personal and contact data and automatize change some information.

## 2.2 Product Functions

- Administrators can see and edit the information of all the platform users.
- Teachers can see information related to different courses they teach.
- Teachers can update grading information (create and update student grades).
- Students and parents can see their grades on the sistem.
- The program should be able to connect via email and Telegram to provide important information to the students and parents.
- The program should be able to connect to a person's calendar to provide due-dates for different assignments and important events.
- The program should be able to connect to different services in the future as long as the institutions need it.
- Save time for creating different informs.
- Show information related to notes on a fool-proof way.
- Provide a dedicated space for additional information (advertisement of institutional services), so they don't interfere with the main functionality of the platform.
- Interactive user-related implementations (such as voting on a survey).

## 2.3 User Classes and Characteristics

The users of the aplication can be categorized into the next types:

- Administrative: The user that can modify most of the information, update and move other users.
- Coordinators: Users that are specialized in audit a specific type of information (academic, behaviour, etc), they can add notes to different students and manage a certain type of alert.
- Teachers: User that modifies a subject, it's assignments and can also manage a group of students. They are the ones that modify the grading for their students. Also they can audit a specific group of students if needed.
- Student: User that can see most of their related data and grades. Also they can interact with different student-related-integrations the platform has in the future.
- Parent: User that can see most of their student-asociated data and grades. They can recibe the information via third-party-services and interact with different parents-related-integrations the platform has in the future.

## 2.4 Operating Environment (OE)

Since the application is a web application it can work on any device that has a browser and internet access.

- Device: Desktop computers, laptops, tablets and smartphones.
- Operating System: Microsoft Windows 10 or later, Mac OS, Linux distributions with supported browsers, Android, iOS / iPadOS, ChromeOS.
- Browsers: Mozilla Firefox, Google Chrome, Microsoft Edge, Apple Safari.

The application server that provides the web access to the client must have an environment that support using Kotlin, Spring Boot and PostgreSQL architecture, here's a proposal of an ideal environment:

- OS: Linux (Ubuntu Server LTS or Debian recommended)
- Runtime: Java Virtual Machine (JVM), JDK 21 or later
- Programming language and framework: Kotlin, Spring Boot 4.x
- Database: PostgreSQL 18
- Communication: HTTPS / REST API
- Build System: Gradle with Kotlin DSL
- Web Server: Spring Boot default
- Containerization: Docker

## 2.5 Design and Implementation Constraints

1. This project first version will be made by one person implementing a weekly 4-to-8 hours using the "pomodoro" strategy.
2. The frontend of the application will be done using Angular.
3. The backend of the application will be done using Kotlin and Spring Boot.
4. The domain logic of the application will be done using pure Kotlin.
5. The database intended to be used by the backend is postgreSQL since the information is very relational.
6. The website must support English and Spanish as the main languages.

# 2.6 User Documentation

The usage-instructions will be provided with the application, this way any user authenticated can see what they can do with the application.

Any error encountered will be properly displayed so the user can identify what's going on.

## 2.7 Assumptions and Dependencies

- The users of the application speak either English or Spanish.
- The users of the application should know how percentages work in order to identify the weights of the grades in the final grade.
- The application requires being executed in the Java Virtual Machine (JVM) as well as use the Spring Boot framework since Kotlin is being used as the backend language.
- The browser must have JavaScript enabled to get the full experience of the client application.
- The frontend will be created using Angular and Tailwind CSS as a design dependency.

# 3. External Interface Requirements

## 3.1 User Interfaces

**Authentication:**
- Sign in page

**Users Management:**
- User List
- User Details
- Create User
- Edit User
- Delete User Confirmation
- 
- Administrator Coordinator Management
- Administrator Student Management
- Administrator Teacher Management

**Dashboard:**
- Administrator Dashboard
- Coordinator Dashboard
- Teacher Dashboard
- Student Dashboard

**Grades:**
- Teacher Resume
- Teacher Subject-Specific View
- Teacher Student-Audit View
- Student Resume
- Subject-Specific View

**News & Announcements:**
- Administrator Announcement Configuration
- Student Announcement View