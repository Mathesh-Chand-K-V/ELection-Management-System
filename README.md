# ELection-Management-System

A desktop-based election system built using Python (Tkinter) and MySQL, supporting multiple voting methods. This project simulates a real-world voting environment with admin control and voter authentication.

---

## Features

### Admin Panel

* Secure login using password stored in database
* Select voting mode:

  * FPTP (First Past The Post)
  * Approval Voting
  * IRV (Instant Runoff Voting)

### Voter Panel

* Voter authentication using:

  * Name
  * Voter Number
* Prevents duplicate voting
* Dynamic UI based on selected voting mode

### Voting Systems Implemented

#### 1. FPTP (First Past The Post)

* Each voter selects one candidate
* Candidate with highest votes wins

#### 2. Approval Voting

* Voters can select multiple candidates
* Candidate with most approvals wins

#### 3. IRV (Instant Runoff Voting)

* Voters rank candidates by preference
* Lowest-ranked candidates are eliminated in rounds
* Ensures majority winner

---

## Tech Stack

* Frontend: Tkinter (Python GUI)
* Backend: Python
* Database: MySQL (via PyMySQL)

---

## Database Structure

### Tables Required

#### `candidates`

| Column | Type    |
| ------ | ------- |
| name   | VARCHAR |

#### `voters`

| Column       | Type    |
| ------------ | ------- |
| name         | VARCHAR |
| voter_number | INT     |

#### `admin`

| Column   | Type    |
| -------- | ------- |
| password | VARCHAR |

#### `winners`

| Column      | Type    |
| ----------- | ------- |
| election_id | INT     |
| winner      | VARCHAR |

---

## Setup Instructions

### 1. Clone Repository

```
git clone https://github.com/your-username/election-system.git
cd election-system
```

### 2. Install Dependencies

```
pip install pymysql
```

### 3. Configure Database

* Create a MySQL database named:

```
election
```

* Create the required tables (see above)
* Insert initial data for:

  * candidates
  * voters
  * admin password

### 4. Update Database Credentials

Modify these in the script:

```
DB_USER = 'root'
DB_PASSWORD = 'your_password'
DB_HOST = 'localhost'
DB_DATABASE = 'election'
```

### 5. Run the Application

```
python main.py
```

---

## How It Works

* Admin selects a voting mode
* Voters authenticate using name + voter number
* Based on mode:

  * Voting UI is dynamically generated
* Votes are processed
* Winner is calculated
* Result is stored in the database

---

## Limitations

* No encryption for passwords
* No session persistence
* Basic UI
* Single election support

---

## Future Improvements

* Add secure password hashing
* Store votes permanently in DB
* Multi-election support
* Web-based version (Flask/Django)
* Real-time result dashboard
* Role-based access control

---

## Screens Overview

* Fullscreen main window
* Admin login popup
* Voting interfaces per mode
* Dynamic candidate rendering

---

## Author

Mathesh Chand

---

## License

This project is open-source and free to use for learning purposes.
