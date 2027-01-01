# Authentication Classes — Class Specifications

## 1. Student — entity — `studentwallet.model`
**Purpose:** a registered student's identity and credentials. Owns exactly one wallet.

| Visibility | Attribute | Type |
|---|---|---|
| - | username | String |
| - | fullName | String |
| - | passwordHash | String |
| - | salt | String |
| - | wallet | Wallet |

| Visibility | Operation | Returns |
|---|---|---|
| + | Student(username: String, fullName: String, passwordHash: String, salt: String) | (constructor; creates its own Wallet) |
| + | getUsername() | String |
| + | getFullName() | String |
| + | setFullName(fullName: String) | void |
| + | getPasswordHash() | String |
| + | getSalt() | String |
| + | getWallet() | Wallet |

**Relationships: composition, Student ◆— 1 `Wallet` (role `wallet`): the wallet is created with the student and dies with it.
**Rules:** the username never changes (UC-10), so there is no `setUsername`.

## 2. PasswordHasher — support — `studentwallet.util`
**Purpose:** salted password hashing (NFR-01). No attributes.

| Visibility | Operation | Returns |
|---|---|---|
| + | PasswordHasher() | (constructor) |
| + | generateSalt() | String |
| + | hash(password: String, salt: String) | String |
| + | verify(password: String, salt: String, expectedHash: String) | boolean |

**Rules:** the same password with two different salts gives two different hashes. `verify` returns false for a wrong password. A null password throws `IllegalArgumentException`. The algorithm is chosen in Week 3 and must be salted and come from the JDK.

## 3. StudentRepository — support — `studentwallet.util`
**Purpose:** in-memory store of students (decision D2). Data is lost when the application stops.

| Visibility | Attribute | Type |
|---|---|---|
| - | students | Map<String, Student> |

| Visibility | Operation | Returns |
|---|---|---|
| + | StudentRepository() | (constructor) |
| + | save(student: Student) | void |
| + | existsByUsername(username: String) | boolean |
| + | findByUsername(username: String) | Student (null when not found) |
| + | count() | int |

**Relationships:** association, StudentRepository — 0..* `Student` (role `students`).
**Rules:** the key is the trimmed lower-case username. `save` throws `IllegalArgumentException` if the username already exists.

## 4. AuthController — control — `studentwallet.controller`
**Purpose:** all decisions for registration, login, logout and profile name change.

| Visibility | Attribute | Type |
|---|---|---|
| - | studentRepository | StudentRepository |
| - | passwordHasher | PasswordHasher |
| - | validator | Validator |
| - | sessionManager | SessionManager |

| Visibility | Operation | Returns |
|---|---|---|
| + | AuthController(studentRepository: StudentRepository, passwordHasher: PasswordHasher, validator: Validator, sessionManager: SessionManager) | (constructor) |
| + | register(fullName: String, username: String, password: String, confirmPassword: String) | Student |
| + | login(username: String, password: String) | String (session id) |
| + | logout(sessionId: String) | void |
| + | updateFullName(student: Student, newFullName: String) | void |

**Rules:**
- `register` (UC-01): checks BR-01 to BR-04 and the duplicate username, stores a salted hash, creates the student with an empty wallet. Failure throws `IllegalArgumentException` with a clear message ("Username already taken" for a duplicate) and stores nothing.
- `login` (UC-02): empty field throws `IllegalArgumentException("Username and password are required")`. Unknown username or wrong password throws `IllegalArgumentException("Invalid username or password")`, the **same** message for both (FR-04). Success creates a session and returns its id.
- `logout` (UC-03): ends the session. An unknown or expired id does nothing and throws nothing.
- `updateFullName` (UC-10): the student comes from the session, never from a form field (FR-18). An invalid name (BR-01) throws and keeps the old name.

**Relationships:** dependency/association with `StudentRepository`, `PasswordHasher`, `Validator`, `SessionManager`; uses `Student`.

## 5. SessionManager — support — `studentwallet.web`
**Purpose:** maps a session id to the logged-in student and applies the 30-minute inactivity timeout (NFR-02).

| Visibility | Attribute | Type |
|---|---|---|
| - | sessions | Map<String, Student> |
| - | lastAccess | Map<String, Long> |
| - | timeoutMillis | long |

| Visibility | Operation | Returns |
|---|---|---|
| + | SessionManager() | (constructor, timeout 30 minutes) |
| + | SessionManager(timeoutMillis: long) | (constructor, used by tests with a short timeout) |
| + | createSession(student: Student) | String (unguessable id) |
| + | getStudent(sessionId: String) | Student (null if unknown or expired; refreshes last access when valid) |
| + | endSession(sessionId: String) | void |
| + | isActive(sessionId: String) | boolean |

**Relationships:** association, SessionManager — 0..* `Student` (role `sessions`).

## 6. What these classes need from other members (proposed, to be confirmed)

| Needs | From | Operation |
|---|---|---|
| `Validator` | Thomas | `isValidFullName(fullName: String): boolean` (BR-01), `isValidUsername(username: String): boolean` (BR-02 format), `isValidPassword(password: String): boolean` (BR-03). Matching passwords (BR-04) is checked in `AuthController` |
| `Wallet` | Yoseph | a public no-argument constructor `Wallet()` |
| `PageRenderer` | Werkneh | `renderLoginPage(message: String): String`, `renderDashboard(student: Student): String` |
| `WebServer` | Bisrat | on every protected request calls `sessionManager.getStudent(sessionId)` and redirects to login when it returns null |

## 7. Traceability

| Class | Requirements | Use cases |
|---|---|---|
| Student | FR-01, FR-06, FR-18 | UC-01, UC-10 |
| PasswordHasher | FR-01, FR-03, NFR-01 | UC-01, UC-02 |
| StudentRepository | FR-01, FR-02, FR-03 | UC-01, UC-02 |
| AuthController | FR-01 to FR-06, FR-19 | UC-01, UC-02, UC-03, UC-10 |
| SessionManager | FR-03, FR-05, FR-18, NFR-02 | UC-02, UC-03 |