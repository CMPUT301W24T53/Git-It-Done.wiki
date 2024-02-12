//template
## //Class
#//Class type

| Responsibilities | Collaborators |
|-----|-----|
| Be a class | Other classes |

## Organizer

### EventManager
| Responsibilities | Collaborators |
|-----|-----|
| Create new event with a unique QR code for attendee check-in | QRGenerator |
| Reuse existing QR code for attendee check-in | QRDB |
| Create new event and generate unique promotional QR code which links to event description and event poster in app | QRGenerator, PosterGenerator |
| Share generator QR code image to other apps to enable emailing or updating documents with the QR code ||


### QRGenerator
| Responsibilities | Collaborators |
|-----|-----|
| Create unique QR code in database | QRDB |
| Store created QR codes in database | QRDB |

### AttendanceTracker
| Responsibilities | Collaborators |
|-----|-----|
| View list of attendees who have checked into event | AttendeeDB |
| See how many times an attendee has checked into an event | AttendeeDB |
| Track real-time attendance and alert organizer for important milestones ||
| View on a map where attendees are checking in from ||

### PosterGenerator
| Responsibilities | Collaborators |
|-----|-----|
| Create event poster providing visual information to attendees ||

### QRDB
| Responsibilities | Collaborators |
|-----|-----|
| Store created QR codes |

### QRDBConnector
| Responsibilities | Collaborators |
|-----|-----|
| Connects to the Firebase Firestore database| QRDB |


## Attendee

### AttendeeCheckIn
| Responsibilities | Collaborators |
|-----|-----|
| Increase number of times an attendee has checked in to an event| AttendeeDB |
| Check-in by scanning QR code | QRDB |

### AttendeeProfileManager
| Responsibilities | Collaborators |
|-----|-----|
| Allows for attendee to upload profile pictures ||
| Allows for attendee to remove profile pictures ||
| Allows for attendee to update personal information such as name, homepage, and contact information ||

### AttendeeNotifications
| Responsibilities | Collaborators |
|-----|-----|
| Receives push notification from event organizers containing important updates ||

### AttendeeDB
| Responsibilities | Collaborators |
|-----|-----|
| Store list of all attendees for an event ||
| Store information regarding whether an attendee has checked in ||
| Store number of times each attendee has signed into an event ||

### AttendeeDBConnector
| Responsibilities | Collaborators |
|-----|-----|
| Connects to the Firebase Firestore database| AttendeeDB |


## Both

### GeolocationToggle
| Responsibilities | Collaborators |
|-----|-----|
| Allow for toggling of geolocation tracking for event verification ||

## Administrator

### AdministratorRemove
| Responsibilities | Collaborators |
|-----|-----|
| Be able to remove events ||
| Be able to remove profiles ||
| Be able to remove images ||

### AdministratorBrowse
| Responsibilities | Collaborators |
|-----|-----|
| Be able to browse events ||
| Be able to browse profiles ||
| Be able to browse images ||