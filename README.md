<img src="assets/bookbridge.png" width="80" alt="BookBridge app icon">

# BookBridge (Year 2023)

BookBridge is a Flutter mobile marketplace for secondhand books. A reader can find a title, check the condition of the copy on offer, and start a conversation with its seller from the listing.

The team built BookBridge for the **6002CEM Mobile App Development** course at Coventry University, UK. The project gives readers a way to pass on books they have finished and helps buyers judge the condition of a used copy before agreeing to a trade.

## From listing to conversation

1. **List a book.** The seller enters the title, author, publication year, summary, and asking price. A cover photo helps readers recognise the book, while a separate condition photo shows the copy they would receive. Sellers can find and remove their listings in **My Books**.
2. **Find a copy.** Readers can browse the newest listings first or search by the beginning of a title. Opening a listing brings its photos, price, and seller rating together.
3. **Ask the seller.** A buyer can open a chat from the listing and ask about details such as a marked page. Either participant can send text or a photo from the camera or gallery, then return to the conversation through the inbox.
4. **Rate the seller.** After a trade, the seller taps **End Conversation** to invite the buyer to leave an optional star rating. The seller's average appears on their profile and alongside their listings. The seller can remove the book from **My Books** once it sells.

## Accounts and navigation

- **Registration and sign-in.** The forms flag missing fields and invalid email formats. Registration requires a password of at least eight characters.
- **Profile.** The side menu opens the signed-in reader's profile, including their username, email, seller rating, birth date, and gender.
- **Help and sign-out.** Readers can open the Help Center from the sign-in screen or the side menu. Signing out from the menu returns them to sign-in.

## Screenshots

| Browse the catalogue | Search by title | Inspect a listing |
| --- | --- | --- |
| <img src="assets/screenshots/browse.png" width="220" alt="Home feed showing The Familiars and its asking price"> | <img src="assets/screenshots/search.png" width="220" alt="Typing brave narrows the results to Brave New World"> | <img src="assets/screenshots/book-details.png" width="220" alt="Listing for The Alchemist with its cover, price, author, year, and summary"> |

| Manage your books | Add a book | Open the inbox |
| --- | --- | --- |
| <img src="assets/screenshots/my-books.png" width="220" alt="My Books showing the seller's listings and their delete buttons"> | <img src="assets/screenshots/add-book.png" width="220" alt="Add Book form with fields for a cover photo and a photo of the book's condition"> | <img src="assets/screenshots/inbox.png" width="220" alt="Inbox with separate conversations for two book listings"> |

| Ask for a photo | Request a rating | Rate the seller |
| --- | --- | --- |
| <img src="assets/screenshots/book-chat.png" width="220" alt="Buyer asks to see inside The Familiars and the seller replies with a photo"> | <img src="assets/screenshots/rating-request.png" width="220" alt="End-of-trade chat message inviting the buyer to rate the seller"> | <img src="assets/screenshots/seller-rating.png" width="220" alt="Seller rating dialog with selectable stars and a Rate button"> |

<details>
<summary>Listing actions for buyers and sellers</summary>

The **Chat** button opens the buyer's existing conversation about that listing or starts one on first contact. Sellers see an ownership message on their own listings. When adding a book, sellers can take a photo or choose one from their gallery.

| Buyer's view | Seller's view | Choose a listing photo |
| --- | --- | --- |
| <img src="assets/screenshots/buyer-listing.png" width="220" alt="Another reader's listing with a Chat button below the seller information"> | <img src="assets/screenshots/seller-listing.png" width="220" alt="Seller's own listing showing the message You uploaded this book"> | <img src="assets/screenshots/photo-picker.png" width="220" alt="Gallery and Camera options on the Add Book screen"> |

</details>

<details>
<summary>Sign-in, registration, and profile screens</summary>

| Sign in | Create an account | View your profile |
| --- | --- | --- |
| <img src="assets/screenshots/sign-in.png" width="220" alt="BookBridge welcome screen with email and password fields"> | <img src="assets/screenshots/sign-up.png" width="220" alt="BookBridge sign-up screen with profile and account fields"> | <img src="assets/screenshots/profile.png" width="220" alt="Profile showing the seller rating, with personal details hidden"> |

</details>

## How it works

The Flutter client is written in Dart and organised around Model–View–ViewModel (MVVM). For example, the catalogue screen uses a `StreamBuilder` to display the newest listings as Firestore updates arrive. Each listing also stores a lowercase copy of its title so a reader can search for the beginning of a title regardless of capitalisation.

| Service | Role in BookBridge |
| --- | --- |
| Firebase Authentication | Handles email and password registration and sign-in. |
| Cloud Firestore | Stores profiles, listings, conversations, and ratings. The catalogue and chat screens listen for updates so new listings and messages appear as they arrive. |
| Cloud Storage for Firebase | Stores cover photos, condition photos, and chat images. Listings and messages refer to the stored files. |

## System flowcharts

### Frontend · Flutter screens

The home catalogue is the starting point for browsing. A buyer can enter a conversation from a book listing and return to it later through the inbox.

```mermaid
flowchart TD
    login["Sign in"] -->|New reader| register["Create account"]
    login -->|Signed in| home["Home catalogue"]
    register -->|Registered| home
    home -->|Browse or search by title| book["Book details"]
    book --> own{"Your listing?"}
    own -->|Yes| owner["Show ownership message"]
    own -->|No · tap Chat| chat["Chat about this book"]
    home -->|Open inbox| inbox["Choose a conversation"]
    inbox --> chat
    chat -->|End Conversation| prompt["Rating invitation in chat"]
    prompt -->|Buyer opts in| stars["Rate the seller"]
    home -->|Side menu| mine["My Books"]
    mine -->|Add New Book| form["Enter details and select photos"]
    form -->|Upload| mine
    mine -->|Delete a listing| mine
```

### Backend · Firebase data flow

The Flutter client calls the Firebase services directly. For a photo message, it uploads the image to Cloud Storage and writes its storage path into a Firestore message. The recipient's chat receives the message through a listener and uses the path to load the photo.

```mermaid
flowchart TD
    app["Flutter client"]
    app -->|Register or sign in| auth["Firebase Authentication"]
    auth -->|Current user ID| app
    app -->|Read, write, and listen| db["Cloud Firestore"]
    app -->|Upload photos or fetch download URLs| storage["Cloud Storage"]

    db -->|Register or view profile| users["users · account details and seller average"]
    db -->|Publish, search, or delete| books["books · listing details and photo paths"]
    db -->|Find or create a conversation| chats["chats · members and related book"]
    chats --> messages["messages subcollection · text, photo paths, rating prompts"]
    db -->|Record feedback and totals| ratings["ratings · seller totals and individual ratings"]
    db -->|Listing and message snapshots| app
    storage --> files["BookCover · BookCondition · ChatPhotos"]
```

On registration, the client creates the profile and initial rating records using the Firebase user ID. When a buyer rates a seller, the client updates the rating records and writes the new average to the seller's profile.

## Team contributions

| Contributor | Modules credited in the final report |
| --- | --- |
| Lau Wan Jing | Home catalogue, book details, title search, My Books, and listing creation |
| Andrea Tantay Gonzales | Inbox and real-time buyer–seller chat, including photo messages |
| Tan Zhi Shan | Registration, sign-in, seller ratings, and user profiles |

## Proposed improvements

The final report proposes catalogue filters and wishlists to help readers find and save books, chat notifications for incoming enquiries, and a sold status so buyers can see when a copy has changed hands.

## Final report

[Read the BookBridge final report (PDF)](https://drive.google.com/file/d/10DnoWZGKDGEotFLrNiAh6wXh4Trl_qRa/view?usp=sharing)

---

Showcase text and flowcharts © 2026 Lau Wan Jing. All rights reserved.
