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

    Homepage --> HomeFragment
    Homepage --> MapFragment
    Homepage --> AddMoodEventFragment
    Homepage --> HistoryFragment
    Homepage --> ProfileFragment
    HomePage --> FragmentManager
    HomePage --> FragmentTransaction

    LoginPage --> LocationHandler

    SignupPage --> ParticipantRepository
    SignupPage --> Participant

    AddMoodEventFragment --> MoodEventRepository
    AddMoodEventFragment --> ParticipantRepository

    HistoryFragment --> HistoryMoodEventArrayAdapter
    HistoryFragment --> MoodEventRepository
    HistoryFragment --> ParticipantRepository
    HistoryFragment --> MoodEvent

    HomeFragment --> HomeMoodEventArrayAdapter
    HomeFragment --> MoodEventRepository
    HomeFragment --> MoodEvent

    ProfileFragment --> MoodEvent
    ProfileFragment --> SettingsFragment

    SettingsFragment --> ParticipantRepository

    %%model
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

    %%repository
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

    %%firebase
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

    %%controller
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
        +HistoryMoodEventArrayAdapter(context, events)
        +getView(position, convertView, parent)
        +getSelectedEvents()
    }

    %%utils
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

    %%view
    class HomePage {
        -ActivityHomePageBinding binding
        -replaceFragment(Fragment): void
        +selectHomeNavigation(): void
    }

    class LoginPage {
        -LocationHandler locationHandler
        -ActivityResultLauncher<String> locationPermissionLauncher
        -EditText emailEditText
        -EditText passwordEditText
        -FirebaseAuth mAuth
        -signInUser(String, String, OnSuccessListener, OnFailureListener): void
    }

    class MainActivity {    }

    class SignupPage {
        -static final String TAG
        -static final int MIN_USERNAME_LENGTH
        -static final int MIN_PASSWORD_LENGTH
        -static final String USERNAME_PATTERN
        -EditText usernameEditText
        -EditText emailEditText
        -EditText passwordEditText
        -EditText firstNameEditText
        -EditText lastNameEditText
        -ProgressBar progressBar
        -Button signupButton
        -FirebaseAuth mAuth
        -ParticipantRepository participantRepository
        -initializeUI(): void
        -setupListeners(): void
        -attemptSignup(): void
        -validateInputFields(String, String, String, String, String): boolean
        -checkUsernameAvailability(String, String, String, String, String): void
        -createUserAccount(String, String, String, String, String): void
        -updateUserProfile(FirebaseUser, String, String, String, String): void
        -saveUserToFirestore(String, String, String, String): void
        -saveToSharedPreferences(String): void
        -goToHomePage(): void
        -showLoading(boolean): void
    }

    %%fragment
    class AddMoodEventFragment {
        -Spinner emotionalStateSpinner
        -Spinner socialSituationSpinner
        -EditText eventTitleEditText
        -EditText reasonEditText
        -EditText triggerEditText
        -CheckBox locationCheckbox
        -Button saveButton
        -MoodEventRepository moodEventRepository
        -ParticipantRepository participantRepository
        -LocationHandler locationHandler
        -ActivityResultLauncher~String~ requestPermissionLauncher
        -saveMoodEvent(): void
        -getCurrentUsername(): String
    }

    class HistoryFragment {
        -ListView moodEventListView
        -ArrayList<MoodEvent> moodEventArrayList
        -HistoryMoodEventArrayAdapter moodArrayAdapter
        -MoodEventRepository moodsRepo
        -ParticipantRepository userRepo
        -Set<MoodEvent> selectedEvents
        -String username
        -DocumentReference participantRef
        -FloatingActionButton filterButton
        -ArrayList<MoodEvent> allMoodEvents
        -boolean isFilteringByWeek
        -MoodEvent.EmotionalState selectedEmotionalState
        -String searchKeyword
        -fetchParticipantAndLoadEvents(): void
        -loadMoodEvents(): void
        -showDeleteConfirmationDialog(): void
        -deleteSelectedMoodEvents(): void
        -showMoodDetailsDialog(MoodEvent): void
        -showEditMoodDialog(MoodEvent): void
        -showFilterDialog(): void
        -applyFilters(): void
        -filterByRecentWeek(ArrayList<MoodEvent>): ArrayList<MoodEvent>
        -filterByEmotionalState(ArrayList<MoodEvent>, MoodEvent.EmotionalState): ArrayList<MoodEvent>
        -filterByKeyword(ArrayList<MoodEvent>, String): ArrayList<MoodEvent>
        -resetFilters(): void
    }

    class HomeFragment {
        -ArrayList<MoodEvent> moodEventArrayList
        -HomeMoodEventArrayAdapter moodEventArrayAdapter
        -MoodEventRepository moodEventRepository
        -FirebaseAuth mAuth
        -ListView moodEventListView
        -FloatingActionButton filterButton
        -ArrayList<MoodEvent> allMoodEvents
        -boolean isFilteringByWeek
        -MoodEvent.EmotionalState selectedEmotionalState
        -String searchKeyword
        -fetchMoodEvents(): void
        -showMoodDetailsDialog(MoodEvent): void
        -showFilterDialog(): void
        -applyFilters(): void
        -filterByRecentWeek(ArrayList<MoodEvent>): ArrayList<MoodEvent>
        -filterByEmotionalState(ArrayList<MoodEvent>, MoodEvent.EmotionalState): ArrayList<MoodEvent>
        -filterByKeyword(ArrayList<MoodEvent>, String): ArrayList<MoodEvent>
        -resetFilters(): void
    }

    class ProfileFragment {
        +showMoodDetailsDialog(MoodEvent): void
    }

    class SettingsFragment {
        +editName(): void
    }
    
    ```