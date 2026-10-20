# Users

## User
| Responsibilities | Collaborators |
|---|---|
| Know Device ID, name, email | |
| Know system role | Entrant, Admin, CampsiteOwner |
| Know uploaded images | Image |
| Know its own messages | Message |
| Know notification preference | NotificationSystem |
| Update or delete profile | Profile |

## Entrant
| Responsibilities | Collaborators |
| --- | --- |
| Know its account details | User |
| Know active and past reservations | Reservation |
| Search, view, filter campsites | CampsiteList |
| Reserve a campsite | Campsite |
| Rate a campsite | Campsite, CampsiteRating |
| Join campsite waitlist | CampsiteWaitlist |
| Join or leave campsite lottery | CampsiteWaitList , CampsiteLottery |
| Accept or decline campsite lottery win | CampsiteLottery |
| Change notification preference | NotificationSystem |

## CampsiteOwner
| Responsibilities | Collaborators |
| --- | --- |
| Know its account details | User |
| Create, edit, delete, view campsite listings| Campsite |
| Create and update campsite lotteries | Lottery, LotterySystem |
| View campsite reservation history | Campsite |
| Reject reservations | Reservation |
| Send notifications to a user who joined the waitlist | CampsiteWaitlist, Lottery, NotificationSystem |  
| Send message to a user who is using a campsite | User, Entrant, Campsite, MessageSystem | 


## Admin
| Responsibilities | Collaborators |
| --- | --- |
| Browse and remove pictures | Picture, FirebaseDatabase |
| Remove campsites | Campsite, FirebaseDatabase |
| Remove profiles or policy-violating owners | User, CampsiteOwner, AppPolicyGuidelines |
| Review notification logs and message logs | NotificationsLog, MessagesLog |
| Can act as Entrant or CampsiteOwner | User |

## ProfilePage
| Responsibilities | Collaborators |
| --- | --- |
| Display a user’s name, email, phone number, profile picture | User |
| Allow entrants to upload profile pictures | Entrant, Image |
| Allow users to edit user information | User |
| Allow users to delete their profile | User, FirebaseDatabase |
| Allow users to opt out of notifications | User, NotificationSystem |

## LoginPage
| Responsibilities | Collaborators |
| --- | --- |
| Display username and password field | User |
| Create new user account for first time sign-in | User |
| Redirect user to HomePage | HomePage |

## AdminUserManagementPage
| Responsibilities | Collaborators |
| --- | --- |
| Lists all profiles | User, FirebaseDatabase |
| Browse and remove Images | Image |
| Remove profiles | User |
| Show message and notification logs from CampsiteOwner to Entrants | NotificationsLog, MessagesLog |

## HomePage
| Responsibilities | Collaborators |
| --- | --- |
| Display navigation options based on the user's role | User, Entrant, CampsiteOwner, Admin |
| Direct entrants to browse campsite listings | CampsiteListPage |
| Provide access to profile and notifications | ProfilePage, NotificationsPage |
| Direct campsite owners to manage their listings and lotteries | CampsiteListPage, CampsiteLotteryPage |
| Direct admins to campsite and user management | AdminCampsiteListPage, AdminUserManagementPage |

## AppPolicyGuidelines
| Responsibilities | Collaborators |
| --- | --- |
| Know the application's policies and acceptable-use guidelines | |
| Provide policy information for entrants and campsite owners | User |
| Provide policy text for display in the app | AppPolicyGuidelinesPage |
| Provide guidelines relevant to admin moderation | Admin |

## AppPolicyGuidelinesPage
| Responsibilities | Collaborators |
| --- | --- |
| Display the application's policies and guidelines | AppPolicyGuidelines |
| Allow entrants and other users to view policy information | User |
| Provide access to policies from the user's profile | ProfilePage |


# Campsites

## Campsite
| Responsibilities | Collaborators |
|---|---|
| Store campsite details including name, location, amenities, occupancy, price, and rules | CampsiteOwner |
| Maintain campsite availability information | CampsiteAvailability |
| Provide campsite details for users to view | CampsiteDetailsPage |
| Associate active lotteries with the campsite | CampsiteLottery |
| Keep track of reservations for the campsite | Reservation |
| Store the campsite's promotional image and map location | CampsiteOwner |

## CampsiteAvailability
| Responsibilities | Collaborators |
| --- | --- |
| Know available dates and booking periods for a campsite | Campsite, CampsiteOwner |
| Track dates that are already reserved or unavailable | Reservation |
| Check whether requested dates are available | Campsite, Reservation |
| Update availability when reservations are confirmed, cancelled, or rejected | Reservation |
| Provide availability information for browsing and booking | CampsiteListPage, CampsiteBookingPage |

## Reservation
| Responsibilities | Collaborators |
| --- | --- |
| Know entrant, campsite, date, guest count | Entrant, Campsite |
| Know its status (Active, Rejected, Cancelled, Completed) | |
| Know CampsiteOwner who owns the Campsite | CampsiteOwner |
| Confirms acknowledgement of policy and guidelines | Campsite |
| Send confirmation or cancellation notifications | NotificationSystem |
| Export reservation confirmation and details as CSV |  |

## CampsiteLottery
| Responsibilities | Collaborators |
| --- | --- |
| Know time period, number of winners, capacity |  |
| Know one or more campsites | Campsite |
| Know status (Open, Drawn, Closed) |  |
| Draw a random winner at end of lottery period | CampsiteWaitlist |
| Notify lottery participants | NotificationSystem |

 ## CampsiteWaitlist
| Responsibilities | Collaborators |
| --- | --- |
| Allow entrants to join or leave waitlist | Entrant |
| Know entrants in the waitlist | Entrant |
| Enforce waitlist capacity and prevents duplicates | |
| Know entrant’s waiting status (Selected, Not Selected, Accepted, Declined, Waiting) | Entrant |
| Send notifications to entrants who joined the waitlist | NotificationSystem |

## Image
| Responsibilities | Collaborators |
| --- | --- |
| Know owner, image ID, type (Campsite, Profile) | User |
| Uploads and deletes image | FirebaseDatabase |

## Geolocation
| Responsibilities | Collaborators |
| --- | --- |
| Knows global coordinates | |
| Displays campsite location| Campsite |
| Compute distance from device | User |

## QRCode
| Responsibilities | Collaborators |
| --- | --- |
| Knows campsite URL | Campsite |
| Generate unique QR code on campsite creation | Campsite |

## CampsiteListPage
| Responsibilities | Collaborators |
| --- | --- |
| Display summarized campsite information | Campsite |
| Allows users to view, search, filter campsites by location, date, and number of guests | FirebaseDatabase, CampsiteAvailability  |
| Allows users to enter CampsiteDetailsPage | CampsiteDetailsPage |
| Allows CampsiteOwners to view their listings | CampsiteOwner, CampsiteList |


## CampsiteDetailsPage
| Responsibilities | Collaborators |
| --- | --- |
| Know and display full campsite information | Campsite |
| Show campsite promo image | Image |
| Show campsite location on a map | Geolocation |
| Show waitlist and lottery status and option to join or leave | CampsiteWaitlist, CampsiteLottery |
| Allow entrants to rate campsite | Entrant, Campsite |
| Show Campsite QR code | QRCode |

## CampsiteBookingPage
| Responsibilities | Collaborators |
| --- | --- |
| Show available campsites and dates to entrants selected by a lottery | CampsiteLottery, CampsiteAvailability |
| Allow entrants to select a campsite, dates, and number of guests | Entrant, Campsite, Reservation |
| Display reservation details before confirmation | Reservation, Campsite |
| Require acknowledgement of campsite rules and cancellation policy | Campsite, Reservation |
| Allow entrants to confirm or decline a lottery reservation opportunity | Reservation, CampsiteWaitlist, CampsiteLottery |
| Display reservation confirmation and CSV download option | Reservation |

## CampsiteLotteryPage
| Responsibilities | Collaborators |
| --- | --- |
| Display lottery details, registration period, booking period, and status | CampsiteLottery |
| Allow owners to create or update lotteries for one or more campsites | CampsiteOwner, CampsiteLottery, Campsite |
| Allow owners to set winner count and optional waitlist capacity | CampsiteLottery, CampsiteWaitlist |
| Show owners the entrants on a lottery waitlist | CampsiteWaitlist, Entrant |
| Allow entrants to join or leave an open lottery waitlist | Entrant, CampsiteWaitlist |
| Display lottery results after winners are automatically selected | CampsiteLottery |

## CampsiteNotificationPage
| Responsibilities | Collaborators |
| --- | --- |
| Allow campsite owners to compose a notification for lottery waitlist members | CampsiteOwner, CampsiteWaitlist |
| Send notifications to entrants on the selected waitlist | NotificationSystem, CampsiteWaitlist |
| Display the owner's previously sent notifications | NotificationsLog, Notification |

## EditCampsitePage
| Responsibilities | Collaborators |
| --- | --- |
| Allow owners to create or update a campsite listing | CampsiteOwner, Campsite |
| Collect campsite name, amenities, capacity, price, tags, and rules | Campsite |
| Set or update campsite availability | CampsiteAvailability |
| Upload or replace the campsite promotional image | Image |
| Set the campsite map location | Geolocation |
| Save campsite details and generate a QR code for a new listing | FirebaseDatabase, QRCode |

## AdminCampsiteListPage
| Responsibilities | Collaborators |
| --- | --- |
| Display all registered campsites for an admin to browse | Campsite, FirebaseDatabase |
| Show campsite summary information and associated owners | Campsite, CampsiteOwner |
| Allow an admin to open a campsite for review | AdminCampsiteDetailsPage |
| Allow an admin to remove a campsite listing | Admin, Campsite, FirebaseDatabase |

## AdminCampsiteDetailsPage
| Responsibilities | Collaborators |
| --- | --- |
| Display full campsite details and its owner | Campsite, CampsiteOwner |
| Display promotional images associated with the campsite | Image |
| Allow admins to remove inappropriate campsite images | Admin, Image |
| Allow admins to remove a campsite listing | Admin, Campsite, FirebaseDatabase |

# Payments

## Payment
| Responsibilities | Collaborators |
| --- | --- |
| Know the amount associated with a campsite reservation | Reservation, Campsite |
| Know payment and refund status, if payment processing is implemented | Reservation |
| Record a refund associated with a rejected paid reservation | Reservation |
| Store payment or refund records | FirebaseDatabase |

## PaymentPage
| Responsibilities | Collaborators |
| --- | --- |
| Display the campsite reservation price and booking summary | Campsite, Reservation |
| Display payment information and status | Payment |
| Allow entrants to confirm payment if payment processing is implemented | Entrant, Payment |
| Show refund status when a paid reservation is rejected | Payment, Reservation |

# Notifications

## Notification
| Responsibilities | Collaborators |
| --- | --- |
| Know the recipient, content, and time of a notification | User |
| Know the type of notification, such as lottery result or reservation update | CampsiteLottery, Reservation |
| Know whether a notification has been sent or read | NotificationSystem |
| Provide notification details for history and logs | NotificationsLog |

## NotificationSystem
| Responsibilities | Collaborators |
| --- | --- |
| Generate notifications for lottery winners and non-winners | CampsiteLottery, Notification |
| Send reservation confirmation, cancellation, and rejection notifications | Reservation, Notification |
| Send notifications from campsite owners to lottery waitlist entrants | CampsiteOwner, CampsiteWaitlist, Notification |
| Respect users' notification preferences | User |
| Record notifications for later review | NotificationsLog, FirebaseDatabase |

## NotificationsLog
| Responsibilities | Collaborators |
| --- | --- |
| Keep records of notifications sent through the app | Notification |
| Provide campsite owners with their sent-notification history | CampsiteOwner, CampsiteNotificationPage |
| Provide admins with a log of all notifications | Admin, AdminUserManagementPage |
| Retrieve stored notification records | FirebaseDatabase |

## NotificationsPage
| Responsibilities | Collaborators |
| --- | --- |
| Display notifications received by the current user | User, Notification |
| Allow users to view notification details and mark notifications as read | Notification |
| Open related campsite, lottery, or reservation information | Campsite, CampsiteLottery, Reservation |
| Allow users to update their notification preference | User, NotificationSystem |

# Messaging

## Message
| Responsibilities | Collaborators |
| --- | --- |
| Know the sender, recipient, content, and send time | CampsiteOwner, Entrant |
| Know the campsite reservation associated with a message | Reservation |
| Know whether a message has been delivered or read | MessagingSystem |
| Provide message details for display and admin logs | MessagesPage, MessagesLog |

## MessagingSystem
| Responsibilities | Collaborators |
| --- | --- |
| Allow campsite owners to send messages to entrants with reservations | CampsiteOwner, Entrant, Reservation |
| Deliver each message to the intended user | User, Message |
| Retrieve messages associated with a user or reservation | Message, MessagesPage |
| Store message history for admin review | MessagesLog, FirebaseDatabase |

## MessagesLog
| Responsibilities | Collaborators |
| --- | --- |
| Keep records of messages between campsite owners and entrants | Message |
| Provide admins with a log of messages | Admin, AdminUserManagementPage |
| Retrieve stored message records | FirebaseDatabase |

## MessagesPage
| Responsibilities | Collaborators |
| --- | --- |
| Display messages associated with a user's campsite reservation | Message, Reservation |
| Allow campsite owners to compose and send messages to entrants | CampsiteOwner, MessagingSystem |
| Allow entrants to view messages received from campsite owners | Entrant, MessagingSystem |
| Display message history for the relevant reservation | MessagingSystem, Message |

# Database

## FirebaseDatabase
| Responsibilities | Collaborators |
| --- | --- |
| Store and retrieve user profiles and roles | User, Entrant, CampsiteOwner, Admin |
| Store campsite listings, availability, images, and locations | Campsite, CampsiteAvailability, Image, Geolocation |
| Store campsite lotteries and their waitlists | CampsiteLottery, CampsiteWaitlist |
| Store reservations and their current status | Reservation |
| Store notifications and message history | NotificationsLog, MessagesLog |
| Store payment and refund records if payment processing is implemented | Payment |
