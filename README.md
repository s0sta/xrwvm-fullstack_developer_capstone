# xrwvm-fullstack_developer_capstone

## Cars Dealership - Full Stack Developer Capstone Project

This is the IBM Full Stack Software Developer capstone project. The app is a web site for **Cars Dealership**, a national car retailer in the U.S.

### What the app does
- Shows all dealership branches, and lets you filter them by state
- Shows the details and reviews of each dealer
- Lets logged-in users post a review; each review gets a sentiment (positive, neutral or negative)
- Has About Us and Contact Us pages, plus sign-up, login and logout

### Tech
- **Front end:** React, HTML, CSS, Bootstrap
- **Back end:** Django (proxy and user accounts), Node.js + Express with MongoDB (dealers and reviews)
- **Microservice:** Flask sentiment analyzer (NLTK VADER), deployed on IBM Cloud Code Engine
- **DevOps:** GitHub Actions (lint), Docker, Kubernetes
