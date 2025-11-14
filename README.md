# Detection of Suicide-Related Posts in Twitter Data Streams

This is a Java-based web application that functions as a simplified social network with a built-in administrative system for detecting, categorizing, and monitoring suicide-related posts from users.

## About The Project

This system provides a dual-purpose platform:

1.  **Social Networking:** A Twitter-like interface where users can create accounts, post tweets, comment on posts, add friends, and view their social feeds.
2.  **Suicide Post Detection:** An administrative layer that analyzes all user-generated content (posts and comments). It uses a configurable, keyword-based detection engine to categorize posts into four levels of distress (No Distress, Minimal, Moderate, Severe) for monitoring and intervention.

## Features

### User Features
* **Authentication:** Users can register and log in to their accounts.
* **Post Tweets:** Users can post new messages (tweets), including images.
* **Comment on Posts:** Users can add comments to any tweet.
* **Social Feed:** View a feed of tweets from your friends.
* **Friend System:** Search for other users and send/manage friend requests.
* **Profile:** View your own profile and the profiles of other users.

### Admin Features
* **Filter Management:** The "Tweet Admin" can add, view, and manage the keywords used for detection.
* **Category Management:** Keywords are organized into categories (e.g., "Severe Distress").
* **Detection Dashboard:** Manually run the detection algorithm.
* **View Results:** View aggregated reports and dashboards showing the number of posts classified into each distress level.
* **User Management:** View a list of all registered users and their profiles.
* **Content Monitoring:** View all tweets and comments across the entire platform.

## How the Detection Works

The core detection engine is a **keyword-based matching algorithm**.

1.  An administrator defines keywords and assigns them to a distress category (e.g., "Severe").
2.  When the admin runs the detection process, the system scans all user posts and comments.
3.  It checks if any content contains one of the predefined keywords.
4.  The system then counts how many posts fall into each distress category.
5.  These counts are saved to the `results` table and displayed on the admin dashboard.

## Technology Stack

This project is a monolithic Java web application built using classic JSP Model 1 architecture.

| Component | Technology |
| :--- | :--- |
| **Backend** | Java Servlets & JavaServer Pages (JSP) |
| **Database** | MySQL |
| **Database Access** | JDBC (via `connect.jsp`) |
| **Frontend** | HTML, CSS, JavaScript |
| **Libraries** | `json_simple` (JSON parsing) |
| | `mail.jar` (JavaMail) |
| | `cos.jar` (File uploads) |
| | `bouncycastle` (Cryptography) |

## Database Schema

The application uses 8 main tables in a MySQL database:

1.  `user`: Stores user account information and profiles.
2.  `ttopic`: Stores all main tweet posts.
3.  `tcomment`: Stores all comments on tweets.
4.  `categories`: Stores the filter category definitions (e.g., "Severe", "Moderate").
5.  `filter`: Stores the specific keywords for each category.
6.  `results`: Stores the aggregated counts from the detection algorithm.
7.  `frequest`: Manages friend requests and friend relationships.
8.  `fsearch`: Logs friend search history.

---

## Getting Started (How to Run)

This project is a classic "Dynamic Web Project" and is best run using an IDE like Eclipse.

### Prerequisites
* **Java Development Kit (JDK):** [JDK 8](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html) is highly recommended for compatibility.
* **Web Server:** [Apache Tomcat 9](https://tomcat.apache.org/download-90.cgi)
* **IDE:** [Eclipse IDE for Enterprise Java and Web Developers](https://www.eclipse.org/downloads/packages/)
* **Database:** A MySQL server.

### Installation and Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/srivishnu1644/Detection-of-suicide-related-posts.git](https://github.com/srivishnu1644/Detection-of-suicide-related-posts.git)
    ```
2.  **Database Setup:**
    * You must have a MySQL database running.
    * Find the `.sql` file in the `Database` folder of this project.
    * Import this `.sql` file into your MySQL database to create all the necessary tables.
    * Update the `connect.jsp` file with your database username, password, and database name.

3.  **Import into Eclipse:**
    * Open Eclipse and go to `File > Import...`.
    * Select `General > Projects from Folder or Archive` and choose the cloned project folder. Eclipse should recognize it as a Dynamic Web Project.

4.  **Configure Tomcat Server:**
    * In Eclipse, go to the **"Servers"** tab (add it via `Window > Show View > Servers`).
    * Right-click and choose `New > Server`.
    * Select `Apache > Tomcat 9.0` and point it to your Tomcat 9 installation directory.

5.  **Run the Project:**
    * Right-click on the project in the "Project Explorer".
    * Select `Run As > Run on Server`.
    * Choose your configured Tomcat 9 server.
    * Eclipse will open a browser window to the application's home page (`index.html`).
