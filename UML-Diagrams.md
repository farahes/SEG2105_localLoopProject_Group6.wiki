This section includes the visual representation of the app's architecture and behavior.

### ✅ Class Diagram

> 📎 [Deliverable 2 UML.pdf](https://github.com/farahes/SEG2105_localLoopProject_Group6/blob/main/UML/Deliverable%202%20UML.pdf)

> 📎 [Deliverable 1 UML.pdf](https://github.com/farahes/SEG2105_localLoopProject_Group6/blob/main/UML/Deliverable%201%20UML.pdf)

<img 
width="1182" 
alt="no-attribute uml built with umple" 
title="no-attribute uml built with umple" 
src="https://github.com/user-attachments/assets/973aa6f5-6a3f-4ba8-9692-f529a72a58a4" />
_no-attribute uml built with umple_

### ✅ Current UML Umple code

_copy and paste `the code below` into the code section in [Umple online](https://cruise.umple.org/umpleonline/)_

```java
// ========== ABSTRACT BASES ==========
class AppCompatActivity {}

// ========== MODELS ==========
class Event {
  String eventId;
  String organizerId;
  String name;
  String description;
  String categoryId;
  double fee;
  long eventStart;
  long eventEnd;

  // Each Event refers to exactly one Category
  1 -- 1 Category;
}

class Category {
  String categoryId;
  String name;
  String description;
}

class RegistrationForm {
  String firstName;
  String lastName;
  String username;
  String email;
  String phone;
  String password;
  String confirmPassword;
  boolean isOrganizer;
  String companyName;
}

// ========== ACCOUNTS ==========u

class UserAccount {
  String userID;
  String firstName;
  String lastName;
  String username;
  String email;
  String phoneNumber;
  String role;
}

class AdminAccount {
  isA UserAccount;
}

class OrganizerAccount {
  isA UserAccount;
  String companyName;

  // Each OrganizerAccount can own many Events
  1 -- * Event;
}

class ParticipantAccount {
  isA UserAccount;
}

// ========== REPOSITORIES ==========
class EventRepository {
  // Repository manages many Events
  1 -- * Event;
}

// ========== VIEWMODELS ==========
class AdminViewModel {
  // ViewModel uses exactly one EventRepository (to manage Events)
  DatabaseReference userRef;
  1 -- * UserAccount;
}

class OrganizerViewModel {
  EventRepository eventRepo;

  1 -- 1 EventRepository;
}

class ParticipantViewModel {
}

class CategoryViewModel {
  DatabaseReference dbRef;
  1 -- * Category;
}

// ========== SERVICES ==========
class LoginService {
  // Auth and user parsing
  FirebaseAuth mAuth;
  DatabaseReference usersRef;
}

// ========== ACTIVITIES ==========
class AdminDashboardActivity {
  isA AppCompatActivity;
  // Activity holds one AdminViewModel
  1 -- 1 AdminViewModel;
}

class OrganizerDashboardActivity {
  isA AppCompatActivity;
  1 -- 1 OrganizerViewModel;
}

class ParticipantDashboardActivity {
  isA AppCompatActivity;
  1 -- 1 ParticipantViewModel;
}

class ManageCategoriesActivity {
  isA AppCompatActivity;
  1 -- 1 CategoryViewModel;
}

class CreateAccountActivity {
  isA AppCompatActivity;
  1 -- 1 RegistrationForm;
}

class LoginActivity {
  isA AppCompatActivity;
  1 -- 1 LoginService;
}

class MainActivity {
  isA AppCompatActivity;
}
```