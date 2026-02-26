# NotificationCenter

NotificationCenter
NotificationCenter class
The NotificationCenter holds all Notification objects that are displayed in the Notifications panel by Rhino. The NotificationCenter is not thread-safe and should only be used in the UI thread.

### Derived Classes:

Namespace: Rhino.Runtime.Notifications

## Constructors (1)

NotificationCenter()
Initializes a new instance of the NotificationCenter class

## Fields (1)

Notifications
A set containing all the <b>Notification</b> instances. Any Notification added will be displayed in the Notifications panel. Any Notification removed will be removed from the Notifications panel, and, if shown modally or queued to be shown modally, will be closed or dequeued from the modal queue.
