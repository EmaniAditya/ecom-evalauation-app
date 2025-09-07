# **Node.js E-commerce Case Study**

Analytics Features Implementation Assignment

🎯 **Objective**

👉  Repository: Academy-Ease/ecom-evalauation-app

# 📋 **Steps to Follow**

1. ## **Download the Repository**

Clone the repo:

2. ## **Initialize Your Own Local Repository**

Remove the old remote and initialize your own:

3. ## **Implement the Required Features**

Add new tables/migrations in MySQL for tracking:

![][image1]	product\_trends ![][image2]	visitor\_logs  
Implement APIs with **bucket-based filtering and date range support**:

![][image1]	/dashboard/products ![][image2]	/dashboard/visitors  
![][image3]	Ensure responses include both startDate and endDate in each bucket.

4. ## **Commit Separately**

![][image3]	Make one commit for the base repo setup.

![][image3]	Make a **separate commit** for your feature changes so they are clearly highlighted.

5. ## **Documentation & Packaging**

   ![][image3]	Write a short **implementation document** (Implementation.md) describing: ![][image2]	Your approach

   ![][image4]	Schema changes

   ![][image1]	API details (endpoints, sample responses) ![][image1]	Any optional features attempted

![][image3]	Zip your repository including code and Implementation.md

6. **Submission**

# 🚀 **Features to Implement**

1. ## **Dashboard – Total Products Tracking**

**Query Parameters:**

|  | Parameter | Type | Required | Format | Options |  |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
|  |  startDate | String | Optional | YYYY-MM-DD | \- |  |
|  |  endDate | String | Optional | YYYY-MM-DD | \- |  |
|  |  bucket | String | Optional | \- | day, week, month |  |
|  |  |  |  |  |  |  |

**Sample Response:**

2. ## **Visitors Tracking**

**Query Parameters:**

|  | Parameter | Type | Required | Format | Options |  |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
|  |  startDate | String | Optional | YYYY-MM-DD | \- |  |
|  |  endDate | String | Optional | YYYY-MM-DD | \- |  |
|  |  bucket | String | Optional | \- | day, week, month |  |
|  |  |  |  |  |  |  |

**Sample Response:**

📦 **Deliverables**

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUAAAAFCAYAAACNbyblAAAATUlEQVR4XmPo6uqaZGxs/B+G//37x8gAYgABAwivWbMmIz4+/gSK4Pfv37lMTU3/ggVXr16dCRKwsLD4uWPHjggGkBkgLSAVQIFIkA4AY4o5AJcKF54AAAAASUVORK5CYII=>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUAAAAFCAYAAACNbyblAAAAS0lEQVR4XmPo6uqaZGxs/B+G//37x8gAYgABAwivWbMmIz4+/gSK4Pfv37lMTU3/ggVBKkACFhYWP3fs2BHBADIDpAWkAigQCdIBAGPUOQJVAORDAAAAAElFTkSuQmCC>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAQAAAAECAYAAACp8Z5+AAAAMElEQVR4XmOwt7f/YGxs/B+Eb926pccA44Cwubn5LxSBvLy8rQwgZSAZEOf///8MALtnHh8vbYMhAAAAAElFTkSuQmCC>

[image4]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUAAAAFCAYAAACNbyblAAAATUlEQVR4XmPo6uqaZGxs/B+G//37x8gAYgABAwivWbMmIz4+/gSK4Pfv37lMTU3/ggVXr16dCRKwsLD4uWPHjggGkBkgLSAVQIFIkA4AY4o5AJcKF54AAAAASUVORK5CYII=>