# FindMyRoomie

FindMyRoomie is a Java-based room rental application that connects property owners with seekers. The platform allows hosts to list available rooms with details, while seekers can browse listings and apply for suitable accommodations. The application uses Java Swing for the user interface and MySQL for backend data storage and management.



# Features
User roles: Host and Seeker
Room listing with details such as description, rent, address, and amenities
Graphical User Interface built using Java Swing
View available rooms
Apply for rooms directly through the platform
Manage applications
MySQL database integration using JDBC
Tech Stack
Java (Core Java, JDBC)
Java Swing (GUI)
MySQL
VS Code (Development Environment)
Setup Instructions


## Clone the repository:

git clone <https://github.com/Akhil-00001/Online-Room-Rental-Platform>


## Navigate to the project folder:

cd FindMyRoomie


## Run the SQL schema file to create the database:

mysql -u root -p < schema.sql


## Compile the Java files:

javac -d . *.java


## Run the application:

java -cp ".;mysql-connector-j-9.6.0.jar" findmyroomie.MainFrame




## Future Improvements
Add authentication and password encryption

Convert to a web-based application
