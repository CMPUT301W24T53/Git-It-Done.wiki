//template
## //Class
#//Class type

| Responsibilities | Collaborators |
|-----|-----|
| Be a class | Other classes |

## Organizer

### QRCodeManager
| Responsibilities | Collaborators |
|-----|-----|
| Create new event and generate unique QR code for attendee check-in |-----|
| Reuse existing QR code for attendee check-in |-----|
| Share generator QR code image to other apps to enable emailing or updating documents with the QR code |-----|
| Create new event and generate unique promotional QR code which links to event description and event poster in app |-----|

### AttendanceTracker
| Responsibilities | Collaborators |
|-----|-----|
| View list of attendees who have checked into event |  |
| Track real-time attendance and alert organizer for important milestones |-----|
| See how many times an attendee has checked into an event |-----|
| View on a map where attendees are checking in from |-----|

### PosterGenerator
| Responsibilities | Collaborators |
|-----|-----|
| Upload event poster providing visual information to attendees |-----|

## Attendee

### AttendeeCheckIn
| Responsibilities | Collaborators |
|-----|-----|
| Check-in by scanning QR code | Other classes |

### AttendeeProfileManager
| Responsibilities | Collaborators |
|-----|-----|
| Allows for attendee to upload profile pictures | Other classes |
| Allows for attendee to remove profile pictures | Other classes |
| Allows for attendee to update personal information such as name, homepage, and contact information | Other classes |

### AttendeeNotifications
| Responsibilities | Collaborators |
|-----|-----|
| Receives push notification from event organizers containing important updates | Other classes |

## Both

### GeolocationToggle
| Responsibilities | Collaborators |
|-----|-----|
| Allow for toggling of geolocation tracking for event verification | Other classes |

## Administrator

### AdministratorRemove
| Responsibilities | Collaborators |
|-----|-----|
| Be able to remove events | Other classes |
| Be able to remove profiles | Other classes |
| Be able to remove images | Other classes |

### AdministratorBrowse
| Responsibilities | Collaborators |
|-----|-----|
| Be able to browse events | Other classes |
| Be able to browse profiles | Other classes |
| Be able to browse images | Other classes |