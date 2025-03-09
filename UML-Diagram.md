```mermaid
classDiagram

    MoodEvent --> EmotionalState
    MoodEvent --> SocialSituation

    MoodEventRepository --> MoodEvent
    MoodEventRepository --> FirebaseService

    ParticipantRepository --> Participant
    ParticipantRepository --> FirebaseService

    MoodEventArrayAdapter --> "0..n" MoodEvent
    HomeMoodEventArrayAdapter --|> MoodEventArrayAdapter
    HomeMoodEventArrayAdapter --> ParticipantRepository
    HomeMoodEventArrayAdapter --> EmotionUtils
    HomeMoodEventArrayAdapter --> ImageHandler

    HistoryMoodEventArrayAdapter --|> MoodEventArrayAdapter
    HistoryMoodEventArrayAdapter --> EmotionUtils

    EmotionUtils --> EmotionalState

    class MoodEvent {
        -String id
        -String title
        -Date timestamp
        -String reason
        -Map~String, Object~ geoInfo
        -DocumentReference participantRef
        -EmotionalState emotionalState
        -SocialSituation socialSituation
        -String trigger

        +MoodEvent()
        +MoodEvent(String title, String reason, EmotionalState emotionalState, DocumentReference participantRef)
        +toString() String
        +generateGeoInfo() Map~String, Object~
        +compareTo()
    }

    class EmotionalState {
        <<enumeration>>
        NONE
        HAPPY
        SAD
        ANGRY
        ANXIOUS
        NEUTRAL
        CONFUSED
        FEARFUL
        SHAMEFUL
        SURPRISED
    }

    class SocialSituation {
        <<enumeration>>
        NONE
        ALONE
        WITH_ONE_OTHER_PERSON
        WITH_TWO_TO_SEVERAL_PEOPLE
        WITH_FAMILY
        WITH_FRIENDS
        WITH_COWORKERS
        WITH_STRANGERS

        +toString() String
        -capitalizeFully()$ String
    }

    class Participant {
        -String username
        -String email
        -String firstName
        -String lastName
        -String profilePicture
        -List~String~ followers
        -List~String~ following

        +Participant()
        +Participant(String username, String email, String firstName, String lastName)
        +toString()
    }

    class MoodEventRepository {
        -FirebaseService firebaseService
        -String TAG$
        +MoodEventRepository()
        -getMoodEventCollRef() CollectionReference
        +fetchEventsWithParticipantRef(participantRef, onSuccessListener, onFailureListener)
        +listenForEventsWithParticipantRef(participantRef, onSuccessListener, onFailureListener)
        +listenForEventsFromFollowing(username, onSuccessListener, onFailureListener)
        +addMoodEvent(moodEvent, onSuccessListener, onFailureListener)
        +deleteMoodEvent(moodEvent, onSuccessListener, onFailureListener)
        +updateMoodEvent(moodEvent, onSuccessListener, onFailureListener)
    }

    class ParticipantRepository {
        -FirebaseService firebaseService
        +ParticipantRepository()
        -getParticipantCollRef() CollectionReference
        +fetchBaseParticipant(username, onSuccessListener, onFailureListener)
        +fetchParticipant(username, onSuccessListener, onFailureListener)
        +fetchParticipantByRef(participantRef, onSuccessListener, onFailureListener)
        +getParticipantRef(username)
        +fetchFollowersAndFollowing(participant, onSuccessListener, onFailureListener)
        +fetchFollowers(username, onSuccessListener, onFailureListener)
        +fetchFollowing(username, onSuccessListener, onFailureListener)
        +addParticipant(participant, onSuccessListener, onFailureListener)
        +addFollower(username, followerUsername, onSuccessListener, onFailureListener)
        +addFollowing(username, followingUsername, onSuccessListener, onFailureListener)
        +checkIfUsernameExists(username, onSuccessListener, onFailureListener)
        +checkIfAlreadyFollowed(username, followerUsername, onSuccessListener, onFailureListener)
        +checkIfAlreadyFollowing(username, followingUsername, onSuccessListener, onFailureListener)
    }

    class FirebaseService {
        -Boolean ISINITIALIZED$
        -FirebaseFirestore db
        +FirebaseService()
        +getDb() FirebaseFirestore
    }

    class OnMoodEventClickListener {
        <<interface>>
        +onMoodClickEvent(MoodEvent moodEvent)
    }

    class MoodEventArrayAdapter {
        <<Abstract>>
        #Context context
        #ArrayList<MoodEvent> events
        #FirebaseAuth mAuth
        #OnMoodEventClickListener clickListener
        +MoodEventArrayAdapter(context, events)
        +setOnMoodEventClickListener(listener)
    }

    class HomeMoodEventArrayAdapter {
        +HomeMoodEventArrayAdapter(context, events)
        +getView(position, convertView, parent)
    }

    class HistoryMoodEventArrayAdapter {
        -Set~MoodEvent~ selectedEvents
        -String participantUsername
        + HistoryMoodEventArrayAdapter(context, events)
        +getView(position, convertView, parent)
        +getSelectedEvents()
    }

    class EmotionUtils {
        -HashMap~EmotionalState, String~$ emotionEmoticonMap
        +getEmoticon(emotion)$ String
        +getColorResource(emotion)$ int
    }

    class ImageHandler {
        +int MAXIMAGESIZE$
        +float SCALEFACTOR$
        +compressImageToBase64(context, uri)$ String
        +compressBitmapToBase64(bitmap)$ String
        -scaleBitmap(bitmap)$ Bitmap
        +base64ToBitmap(base64)$ Bitmap
    }

    class LocationHandler {
        -String TAG$
        -LocationHandler instance$
        -Context context
        -FusedLocationProviderClient fusedLocationProviderClient
        -Location lastLocation
        -LocationCallback locationCallback
        +getInstance(context)$ LocationHandler
        +requestLocationPermission(permissionLauncher)
        +fetchUserLocation()
        -requestLocationUpdates()
        +getLastLocation() Location
        +stopLocationUpdates()
    }

    
    ```