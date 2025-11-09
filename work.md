

**![][image1]**

**Test for Front-End Intern**

**Instructions**

1. Attempting all the questions is not mandatory.   
2. **Partially complete solutions are welcome**. We want to see your your approach and understanding, not the final solution.  
3. Once the task is completed, please **share git repository link with postman dump**.

**Objective**

You need to build a **single-page responsive web application** using **React.js** or **Next.js**.  
 The main goal of this assignment is to recreate the **Home Page design** (as shared in the Figma file) and integrate a **contact form** with the provided API endpoint.

This project aims to assess your understanding of responsive design, API integration, form validation, and your overall attention to detail in UI implementation.

**Design Reference**

You can refer to the provided Figma design for both Desktop and Mobile views:  
Figma Link : [**UI Link**](https://www.figma.com/design/1EUuNvrVUVWuYkTG0OmpMj/EZ-Labs-Assignment?node-id=0-1&t=WoUIFHGYARdd1lg0-1)  
**https://www.figma.com/design/1EUuNvrVUVWuYkTG0OmpMj/EZ-Labs-Assignment?node-id=0-1\&t=WoUIFHGYARdd1lg0-1**

You are encouraged to **maintain the design’s visual identity**, but you can also use your **creativity** to enhance the mobile experience, animations, color palette, or layout — as long as the core structure and form remain aligned with the concept.

**Project Requirements**

We are only focusing on the main home page that includes the contact form section as well.

#### **Tech Stack**

#### You may use either of the following:

* React.js (Vite recommended)

* Next.js (above version 14 recommended)

You can use any styling approach:

* CSS / SCSS

* Tailwind CSS

* Bootstrap

**Responsiveness**

The webpage should be fully responsive on mobile, tablet, mini desktop and desktop devices. Ensure that the layout, text, and form elements adjust properly across all screen sizes.

**API Integration**

**Contact Form API Endpoint**: https://vernanbackend.ezlab.in/api/contact-us/  
**Request Method:** `POST`

**NOTE: use the above endpoint in contact form to submit the form details**

#### **Request Example:** {   "name": "Test user",   "email": "testuser@gmail.com",   "phone": "908765498",   "message": "This is a message" }

#### **Expected Response (200)**

{  
  "created\_at": "2025-10-10T05:27:59.371578Z",  
  "email": "testuser@gmail.com",  
  "id": 49,  
  "message": "This is a message",  
  "name": "Test user",  
  "phone": "908765498",  
  "updated\_at": "2025-10-10T05:27:59.371598Z"  
}

**API Integration Use Cases :**

* Empty Form Submission is not allowed ( Validation at Front-End )  
* Email Validation at Front-End (Validation at Front-End )  
* When the form is successfully submitted and the API returns **status 200**, the message  
* **“Form Submitted”** should appear on the screen.

**Creativity Encouraged**

This assignment is open-ended — we welcome creativity and good UX decisions:

* You may adjust the mobile layout for better usability.  
* Add subtle animations, transitions, or hover effects.  
* Use a design color scheme or clean typography with the same font family.  
* Optional enhancements like form reset or loading states are a plus.

### 

### **Deliverables**

* A **working single-page web application**.  
* Responsive layout across all specified screen sizes.  
* Fully functional **contact form with validation** and API integration.  
* Clean, readable, and modular **code structure**.  
* Deployed version using Vercel, Netlify, or GitHub Pages.

[image1]: <data:image/png;base64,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>