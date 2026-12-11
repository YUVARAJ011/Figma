# Ex09 Event Registration Web Application
# Date:09-12-2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
         <!DOCTYPE html>
         <html lang="en">
         <head>
         <meta charset="UTF-8">
         <meta name="viewport" content="width=device-width, initial-scale=1">
         <title>Student Registration</title>
         <style>
           * { box-sizing: border-box; font-family: Arial, sans-serif; }
           body { margin: 0; padding: 15px; background: #9ca3af; }
           form { max-width: 390px; margin: auto; padding: 15px; border-radius: 30px;
                  background: linear-gradient(#fff7c2, #ffe4ec, #d9e8ff); }
           img { width: 100%; padding: 8px; background: white; border-radius: 15px; }
           h2 { text-align: center; color: white; padding: 20px; border-radius: 20px;
                background: linear-gradient(135deg, #27337a, #7c3aed); }
           .page { display: none; }
           .page.active { display: block; }
           input, select { width: 100%; padding: 13px; margin: 7px 0; border: 2px solid #c7cdf0; border-radius: 12px; }
           button { width: 100%; padding: 14px; margin-top: 10px; border: none; border-radius: 25px;
                    color: white; font-weight: bold; cursor: pointer;
                    background: linear-gradient(90deg, #e31e26, #f97316); }
           .back { background: #27337a; }
           #summary { background: white; padding: 15px; border-radius: 15px; line-height: 1.8; overflow-wrap: anywhere; }
         </style>
         </head>
         <body>
         <form id="form">
           <img src="college_logo.png" alt="Saveetha Engineering College">
         
           <div class="page active">
             <h2>Personal Details</h2>
             <input name="Name" placeholder="Full Name" required>
             <input name="Date of Birth" type="date" aria-label="Date of Birth" required>
             <select name="Gender" required>
               <option value="">Gender</option><option>Male</option><option>Female</option><option>Other</option>
             </select>
             <input name="Blood Group" placeholder="Blood Group" required>
             <button type="button" onclick="next()">Next</button>
           </div>
         
           <div class="page">
             <h2>Academic Details</h2>
             <input name="Register Number" placeholder="Register Number" required>
             <input name="Department" placeholder="Department" required>
             <input name="Year" placeholder="Year of Study" required>
             <input name="Section" placeholder="Section" required>
             <button type="button" onclick="next()">Next</button>
             <button type="button" class="back" onclick="show(current - 1)">Back</button>
           </div>
         
           <div class="page">
             <h2>Contact Details</h2>
             <input name="Mobile" type="tel" pattern="[0-9]{10}" placeholder="Mobile Number" required>
             <input name="Email" type="email" placeholder="Email ID" required>
             <input name="Parent Mobile" type="tel" pattern="[0-9]{10}" placeholder="Parent Mobile Number" required>
             <input name="Address" placeholder="Address" required>
             <button type="button" onclick="next()">Next</button>
             <button type="button" class="back" onclick="show(current - 1)">Back</button>
           </div>
         
           <div class="page">
             <h2>Review and Submit</h2>
             <div id="summary"></div>
             <button type="submit">Submit</button>
             <button type="button" class="back" onclick="show(current - 1)">Back</button>
           </div>
         </form>
         
         <script>
           const form = document.getElementById("form");
           const pages = document.querySelectorAll(".page");
           let current = 0;
         
           function show(number) {
             pages[current].classList.remove("active");
             current = number;
             pages[current].classList.add("active");
           }
         
           function next() {
             // check every field on this page before moving on
             for (const field of pages[current].querySelectorAll("input, select")) {
               if (!field.reportValidity()) return;
             }
             if (current === 2) {
               const summary = document.getElementById("summary");
               summary.textContent = "";
               for (const [label, value] of new FormData(form)) {
                 const line = document.createElement("div");
                 line.textContent = label + ": " + value;
                 summary.appendChild(line);
               }
             }
             show(current + 1);
           }
         
           form.addEventListener("submit", (event) => {
             event.preventDefault();
             if (current < 3) return next(); // Enter key works like Next
             alert("Registration successful!");
             form.reset();
             show(0);
           });
         </script>
         </body>
         </html>


# OUTPUT:
<img width="1442" height="732" alt="Screenshot 2026-12-11 122424" src="https://github.com/user-attachments/assets/9dd7b459-db38-4f11-a0df-d2e108ce4d70" />


# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
