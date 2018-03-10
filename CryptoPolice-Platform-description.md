# Login page “/login”

* Login form (mail, password);
* Forgot password form (using mail);
* Registration form (the user activates their own account using mail);

# Profile section “/profile”

* Change user avatar form (maximum image size 1.5 MB);
* Change nickname form (fields: nickname);
* Change user profile form (fields: name, surname, email, country);
* Change Ethereum wallet address form (fields: Ethereum address);
* Change social network form (fields: twitter, facebook, telegram, bitcointalk profile username, bitcointalk profile link, youtube);

### Left sidebar (profile)
* Users details (avatar, email address, joined, last seen date time and activity score)
* Activity score, formula: ( (users posts * 5) + user comments ) / 100
* "Viewed trainings" viewed trainings/total number of trainings;
* "Exam attempts" number of the examination attempts 
### Left sidebar (statistics)
* Approved and disapproved bounty campaign reports
* Approved and disapproved bounty campaign registrations
* Users posts (number of users posts)
* Users comments (number of users comments)

# Dashboard section “/dashboard” 

* Same as profile section, but without profile forms, excluding avatar.
* “Change profile settings” -> Button to profile

### My Bounty Reports	
* View report details (link to report description)
* Report status (disapproved, pending, approved)
* Amount of reward (tokens or stakes), depends on bounty campaign

### Registered bounty campaigns list
* View campaign details (link to bounty campaign)
* Sum of earned tokens or stakes (for each registered campaign)
* Amount of reward (tokens or stakes), depends on bounty campaign

### Exams list
* Grouped by exam
* Percentage score (correct answers / total amount of questions), status: very bad < 50% , good < 90%, excellent > 90%;

# Community section “/”

* Search posts by keyword;
* Post form, with image upload (fields: post title, description, and image, maximum image size 1.5 MB);

### Posts list
* Load more posts button;
* Posts with comments and views count;
* If a post has comments, display lists (3 users) of user avatars 
### Left sidebar (profile)
* Users details (avatar, email address, joined, last seen and activity score)
* Activity score, formula: ( (published posts * 5) + user comments count) / 100
### Left sidebar (statistics)
* Review posts (pending posts from all users)
* Published posts (from all users)
* Total active users (users who logged in platform at least one time)
Right sidebar (users)
* Users list, order by last seen time
	
# Post details section “/post/: slug”

* Post description with (post image, post title, post description, author avatar, author nickname,
created at date time, social shares: Facebook, Twitter, Reddit) 
* Add new comment form to current post;
* Make replies to the comment;
* Remove own comments from the post;

# Academy section “/academy/exam”

### Exams list
* Display the last score;
* Select exam;

# Exam section “exam-task/:slug”
	
### Examination process
* Choose one answer, then go to the next question;
* Complete task at the end of the test;

# Bounty campaign section “/bounty-campaign”

### Bounty reports list
* Filters (by bounty campaign name and report status)
* View report details (link to report description)
* Report status (disapproved, pending, approved)

### Registered bounty campaigns list
* View campaign details (link to bounty campaign)
* Sum of earned tokens or stakes (for each registered campaign)

### Bounty campaigns list
* Status (active - allowed all; open - disallow registration and report, allow viewing; closed - disallow all)
* View campaign details  (link to bounty campaign)

# Bounty registration and report section “/bounty-campaign/:id/:slug”

* Filter (pending, approved, disapproved, my reports (users reports))

### Registration form
* Registration on bounty campaign (for each company different fields)
	
### Reports form 
* Add new report (for each company different fields)

# Notification section “/notification”

Users notificaions list
* Status (new, read)
