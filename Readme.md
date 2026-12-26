# MEN Project Kickoff: Idea & Data Brainstorming

## Introduction

It's almost time to build your own full-stack application!

Before we start coding, let's spend some time thinking about what we want to build, who will use it, and what information our application needs to store.

This is a brainstorming exercise. Your answers do not need to be perfect, and you can change your mind during our project planning session.

## Project Requirements

Your application must:

- Use the MEN stack (MongoDB, Express and Node.js) with EJS.
- Start with our `men-auth-template`.
- Include a total of three schemas, including the existing User schema. One of your additional schemas may be embedded.
- Have a relationship between at least one of your additional schemas and the User schema.
- Include full CRUD functionality for at least one of your additional models.
- Perform at least one meaningful database operation involving your other schema. If it is embedded, you can save or read it through its parent model.
- Use the `isSignedIn` middleware to protect routes that require authentication.
- Have a styled, consistent visual theme.

You do not need to write any application code for this exercise.

## 1. Brainstorm Project Ideas

Think about your interests, hobbies, everyday problems, or applications that could be useful to a business or community.

Here are some ideas to get you started, along with examples of information you might store:

- **Job Application Tracker:** Applications and interviews
- **Study Planner:** Courses and study sessions
- **Restaurant Discovery:** Restaurants and reviews
- **Community Events Platform:** Events and registrations
- **Recipe Sharing Platform:** Recipes and ingredients
- **Book Club Platform:** Books and discussions
- **Maintenance Request Portal:** Maintenance requests and comments
- **Travel Planner:** Trips and destinations
- **Freelance Project Manager:** Projects and tasks
- **Fitness Tracker:** Workouts and exercises
- **Small Business Inventory System:** Products and stock movements

Remember that every idea will also include the existing User schema.

Come up with three potential project ideas:

- Idea 1: Study spot finder (study spots and reviews)
- Idea 2: Padel match organizer (matches and join requests)
- Idea 3: Subscription tracker (subscriptions and payments)

## 2. Choose a Project

**What is your application about?**

Rukn is a website where people share and discover good places to study or work in Bahrain, such as cafés and libraries. The name comes from the Arabic word for "corner".

**Who would use your application?**

Students, bootcamp learners and remote workers in Bahrain.

**What problem does your application solve, or what does it help users accomplish?**

It is hard to know if a place is good for studying before you go. It might be too loud, or have no Wi-Fi or power outlets. Rukn puts this information in one place, with reviews from people who have been there.

**What are three things users should be able to do in your application?**

- Add study spots, and edit or delete the ones they added.
- Browse all study spots and see the details of each one.
- Write a review with a rating for a study spot.

## 3. Brainstorm Your Data

Think about what your application needs to remember, even after a user closes their browser or signs out.

For example, a maintenance request application might need to remember:

- The title of the request
- A description of the problem
- The location
- When the request was submitted
- Whether the problem has been resolved
- The user who submitted the request

Eventually, these pieces of information will become fields in our database schemas.

### Choosing Data Types

As you brainstorm, consider what type of information each field will store.

- **String:** Text, such as a title, description, address or image URL.
- **Number:** A price, quantity, rating or stock count.
- **Boolean:** Information that has two possible states, such as whether a task is completed (true or false).
- **Date:** An appointment date, deadline or submission date.
- **Array:** A list of information, such as tags, ingredients or favorite items.
- **ObjectId:** An ID that can reference another document, such as the user who created a post.
- **Embedded schema:** Information stored inside another document, such as comments inside a maintenance request.

### What about information with limited choices?

Sometimes we want a field to accept only certain values.

For example, a maintenance request might have a status of:

- Pending
- In Progress
- Resolved

Mongoose allows us to limit the accepted values of a String or Number field using something called `enum`.

You don't need to know how to write an `enum` yet. Just consider whether any of your fields should have a limited set of possible values.

### Your First Additional Schema

**What details do you need to store?**

Write each detail alongside its expected data type.

For example:

- title — String
- price — Number
- isAvailable — Boolean

Your fields:

**Spot**

- name — String
- area — String (for example: Manama, Seef, Riffa, Muharraq)
- description — String
- image — String (image URL)
- noiseLevel — String (limited choices: Quiet, Moderate, Loud)
- hasWifi — Boolean
- hasOutlets — Boolean
- owner — ObjectId (reference to a User)
- reviews — Array of embedded Review documents

### Your Second Additional Schema

**What details do you need to store?**

**Review** (embedded inside Spot)

- rating — Number (limited choices: 1, 2, 3, 4, 5)
- text — String
- author — ObjectId (reference to a User)
- createdAt — Date (when the review was posted)

## 4. Think About Your User Schema

Our MEN Auth Template already provides a User schema that allows users to create accounts and sign in.

However, you are allowed to add additional fields to this schema to meet the needs of your application!

For example:

- A profile picture
- A display name
- A short biography
- A city
- A favorite category
- A list of saved items
- A company name

Keep the existing username and password fields, but feel free to add more!

**What additional information, if any, would you like to store about your users? (Put NONE if you don't want to change the User schema at all)**

- NONE

### User Roles (Optional)

Not every user necessarily needs to have the same permissions.

For example:

- **Customer:** Can browse products and submit orders.
- **Employee:** Can update the status of orders.
- **Admin:** Can manage products and users.

Other applications might have roles such as:

- Student and instructor
- Organizer and attendee
- Client and freelancer
- Resident and maintenance staff

You are not required to implement multiple roles. Many applications work perfectly well with just one type of user.

**Would your application benefit from different user roles?**

No. Every user can add spots and write reviews.

**If yes, what would those roles be, and what could each role do?**

Not needed. The person who added a spot is its owner, and only the owner can edit or delete it.

## 5. Think About Relationships

Think back to our Open House application.

Each listing had an `owner`, and each question had an `author`.

These relationships allowed us to identify which user a particular piece of data belonged to.

Your application must also have at least one relationship between an additional schema and the User schema.

**Which of your schemas will be related to the User schema?**

Both Spot and Review.

**Describe the relationship in a sentence.**

For example: Each maintenance request belongs to the user who submitted it.

- Each spot belongs to the user who added it, and a user can add many spots.
- Each review belongs to the user who wrote it, and a spot can have many reviews.

## 6. Think About Functionality and Permissions

Your application must have full CRUD functionality for at least one of your additional models:

- **Create:** Add new data.
- **Read:** View existing data.
- **Update:** Change existing data.
- **Delete:** Remove existing data.

**Which model will have full CRUD functionality?**

Spot

- Create: Add a new study spot.
- Read: View all spots and the details of one spot.
- Update: Edit a spot you added.
- Delete: Delete a spot you added.

Reviews will be created and read through the Spot model.

**What actions should require a user to be signed in?**

- Adding a spot
- Editing a spot (owner only)
- Deleting a spot (owner only)
- Writing a review

Visitors can browse spots and read reviews without signing in.

## 7. Choose a Visual Theme

Your application should have a consistent appearance.

Start thinking about how you would like your application to look and feel.

For example:

- Minimal and modern
- Elegant and sophisticated
- Bright and playful
- Warm and welcoming
- Professional and corporate
- Dark and futuristic

**Which style would suit your application?**

Warm and welcoming, like a cozy café. Photos of the spots will be the main focus.

**What colors would you like to use?**

- Dark brown for text
- Cream for the background
- Olive green for buttons and links
- White for cards

**Are there any websites or applications that inspire you?**

Google Maps for place details and reviews, and Pinterest for the photo card layout.

You do not need to create a wireframe or choose exact colors yet.

## 8. Explore Stretch Goals

A stretch goal is an optional feature that you can work on after your application's essential features are complete.

One way to add interesting functionality to your application is by using an external API.

An external API allows your application to request information or functionality from another service.

For example, instead of building your own mapping software, your application could use a maps API to display locations.

Some ideas include:

- **Maps:** Display locations or nearby places.
- **Artificial Intelligence:** Add an AI assistant or recommendation feature.
- **Recipes and Nutrition:** Search recipes or retrieve food information.
- **Weather:** Display weather forecasts.
- **Books:** Retrieve book information and covers.
- **Currency Conversion:** Convert prices between currencies.
- **Image Upload:** Use a file upload or image hosting service to allow users to upload their own images.

You don't need to know how these services work yet. Keep in mind that some public APIs require an account, an API key or payment.

**Are there any additional features or APIs you would be interested in exploring?**

- Filters by area, noise level, Wi-Fi and outlets
- Saving favorite spots
- A maps API that shows where each spot is
- Image upload, so users can add their own photos

**How would these features benefit your application's users?**

Filters and maps would help users find a suitable spot near them faster. Favorites would help them return to spots they like. Image upload would make adding a spot easier than finding an image URL.

## 9. Start Thinking About User Stories

A user story describes something a user wants to accomplish.

We normally write user stories using this format:

As a [type of user], I want to [perform an action], so that [reason].

For example:

- As a resident, I want to submit a maintenance request so that I can report a problem in my apartment.
- As a resident, I want to view my previous requests so that I can check their status.
- As a maintenance employee, I want to update the status of a request so that the resident knows when the problem has been resolved.

Write three possible user stories for your application.

If you are considering multiple user roles, remember to think about each type of user.

1. As a student, I want to browse study spots and see their noise level, Wi-Fi and outlets, so that I can choose a place that suits me.
2. As a signed-in user, I want to add a study spot and edit it later, so that I can share accurate information with others.
3. As a signed-in user, I want to write a review for a spot I visited, so that other people know what to expect.
