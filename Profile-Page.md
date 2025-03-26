> # Purpose:
The Profile Page allows users to:

* View their personal details (name, email, etc.)

* Update their profile picture

* Navigate to settings and progress pages

* View their preferred gym (if selected)

# Component Logic:
  useEffect()
* Fetches user data from Firestore on component load.
### Retrieves:

 * name

 * username

 * email (from Firebase Auth)

 * photoURL (defaults to avatar if not present)

 * joined date

 * location field (which can be changed to show saved gym instead)

# Profile Picture Upload
* Users can tap on the profile image to choose a new photo from their gallery.

* The photo is uploaded locally and the photoURL is updated in Firestore.