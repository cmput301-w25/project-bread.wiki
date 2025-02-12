## US 01
<table> <tr> <th colspan="2">MoodEventManager</th> </tr> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td> - Create a mood event with a timestamp, emotional state, optional trigger, and optional social situation<br> - Validate required emotional state input<br> - Store and retrieve mood event details from the database </td> <td> - MoodEventDataHandler (from US 01) (to persist and retrieve mood event data)<br> - MoodEventValidator (from US 01) (to check input correctness)<br> - MoodEventRepository (from US 04) (to manage storage operations) </td> </tr> </table> <table> <tr> <th colspan="2">MoodEventDataHandler</th> </tr> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td> - Manage interactions with the MoodEventRepository<br> - Handle create, update, delete operations for mood events<br> - Ensure that changes reflect properly across all views </td> <td> - MoodEventRepository (from US 04) (to persist and fetch mood event data)<br> - MoodEventManager (from US 01) (to process mood event operations) </td> </tr> </table> <table> <tr> <th colspan="2">MoodEventValidator</th> </tr> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td> - Validate emotional state selection<br> - Ensure event data adheres to formatting rules<br> - Provide error messages for incorrect input </td> <td> - MoodEventManager (from US 01) (to check validation before saving)<br> - MoodEventDataHandler (from US 01) (to ensure valid data is stored) </td> </tr> </table> <table> <tr> <th colspan="2">MoodEventUIHandler</th> </tr> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td> - Display mood event details when selected<br> - Ensure UI consistency across input, editing, and history views<br> - Manage real-time UI updates for mood event changes </td> <td> - MoodEventManager (from US 01) (to retrieve and update event details)<br> - MoodHistoryHandler (from US 04) (to display stored events)<br> - MoodEventStyleManager (from US 01) (to maintain color and icon consistency) </td> </tr> </table> <table> <tr> <th colspan="2">MoodEventStyleManager</th> </tr> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td> - Assign emoticons and colors to depict emotional states<br> - Ensure consistency across mood history and analytics views<br> - Maintain accessibility-friendly visual styles </td> <td> - MoodEventUIHandler (from US 01) (to apply styles)<br> - MoodEventManager (from US 01) (to retrieve emotional states) </td> </tr> </table> <table> <tr> <th colspan="2">MoodEventEditor</th> </tr> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td> - Allow users to modify their own mood events<br> - Ensure proper validation before saving updates<br> - Store modifications in the database </td> <td> - MoodEventManager (from US 01) (to update event details)<br> - MoodEventValidator (from US 01) (to check for correctness)<br> - MoodEventDataHandler (from US 01) (to handle event storage) </td> </tr> </table> <table> <tr> <th colspan="2">MoodEventDeletion</th> </tr> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td> - Provide an option to delete a mood event<br> - Display confirmation before deletion<br> - Ensure permanent removal from the database </td> <td> - MoodEventManager (from US 01) (to delete event)<br> - MoodEventDataHandler (from US 01) (to handle removal)<br> - MoodEventRepository (from US 04) (to delete stored data) </td> </tr> </table>

## US 02
<table>
    <tr>
        <th colspan="2">MoodEventReason</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Store and validate a brief textual reason for a mood event (max 20 characters, 3 words)<br>
            - Ensure text input meets formatting rules<br>
            - Provide feedback if the input is invalid<br>
            - Store and retrieve the reason text from the database
        </td>
        <td>
            - MoodEvent (to attach the reason text)<br>
            - MoodEventRepository (to persist and retrieve reason text)<br>
            - Database (to store and fetch data)
        </td>
    </tr>
</table>
<table>
    <tr>
        <th colspan="2">MoodEventPhoto</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Capture or select an image<br>
            - Display attached image in mood event<br>
            - Ensure proper storage and retrieval of images<br>
            - Store image metadata in the database
        </td>
        <td>
            - MoodEvent (to link images to moods)<br>
            - MoodEventRepository (to persist photo metadata)<br>
            - Database (to store and retrieve image paths)
        </td>
    </tr>
</table>
<table>
    <tr>
        <th colspan="2">MoodEventPhotoCompressor</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Compress images before storing them<br>
            - Validate that the image is under 64KB<br>
            - Provide error handling if an image exceeds the size limit<br>
            - Ensure the image remains viewable after compression<br>
            - Store compressed image metadata in the database
        </td>
        <td>
            - MoodEventPhoto (to manage images)<br>
            - MoodEventRepository (to store compressed images)<br>
            - Database (to save compressed image data)
        </td>
    </tr>
</table>
<table>
    <tr>
        <th colspan="2">MoodEventSocialContext</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Provide a dropdown list of predefined social situations<br>
            - Store and validate the selected social situation<br>
            - Ensure the correct social situation is displayed when viewing a mood event<br>
            - Persist social situation data in the database
        </td>
        <td>
            - MoodEvent (to store the social situation)<br>
            - MoodEventRepository (to persist and retrieve the selection)<br>
            - Database (to store and fetch social context data)
        </td>
    </tr>
</table>


## US 03
<table>
    <tr>
        <th colspan="2">Profile</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Store and manage user profile details (including username)<br>
            - Ensure the username is unique during creation and updates<br>
            - Validate the username against formatting and business rules
        </td>
        <td>
            - User Repository / Database<br>
            - Validation Service (optional)
        </td>
    </tr>
</table>

## US 04
<table>
    <tr>
        <th colspan="2">MoodEvent</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Hold the date/time of the event<br>
            - Store the emotional state (e.g., happy, sad, etc.)<br>
            - Store the "reason why" text description
        </td>
        <td>
            - Participant (from US 05, the owner of the event)
        </td>
    </tr>
</table>
<table>
    <tr>
        <th colspan="2">MoodEventRepository</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Persist (create, update, delete) MoodEvent objects<br>
            - Retrieve mood events based on queries (e.g., all events for a user)
        </td>
        <td>
            - Database or storage mechanism<br>
            - MoodEvent (to read/write data)
        </td>
    </tr>
</table>
<table>
    <tr>
        <th colspan="2">MoodHistory</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Retrieve mood events from the repository<br>
            - Sort mood events in reverse chronological order<br>
            - Apply filtering on the retrieved list (e.g., time-based, emotional state, text-based)<br>
            - Provide a final list of mood events to the participant
        </td>
        <td>
            - MoodEventRepository (to fetch stored events)<br>
            - RecentWeekFilter, EmotionalStateFilter, ReasonTextFilter (for specialized filtering)
        </td>
    </tr>
</table>
<table>
    <tr>
        <th colspan="2">RecentWeekFilter</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Identify mood events that occurred within the last 7 days<br>
            - Filter out all other events
        </td>
        <td>
            - MoodEvent (to check event dates)<br>
            - Date/time utilities (for calculating "one week ago")
        </td>
    </tr>
</table>
<table>
    <tr>
        <th colspan="2">EmotionalStateFilter</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Filter mood events by matching the event’s emotional state to a target state
        </td>
        <td>
            - MoodEvent
        </td>
    </tr>
</table>
<table>
    <tr>
        <th colspan="2">ReasonTextFilter</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Filter mood events by searching for a given keyword in the "reason why" text
        </td>
        <td>
            - MoodEvent
        </td>
    </tr>
</table>

## US 05
<table>
    <tr>
        <th colspan="2">Participant</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Represent a user in the system<br>
            - Manage personal info and associated mood events (from US 04)<br>
            - Provide an identifier for follow relationships
        </td>
        <td>
            - FollowManager (to handle follow requests and permissions)<br>
            - MoodEvent (already defined in US 04)
        </td>
    </tr>
</table>
<table>
    <tr>
        <th colspan="2">FollowManager</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Handle requests from one participant to follow another participant’s recent mood event (US 05.01.01)<br>
            - Grant or deny follow permissions (US 05.02.01)<br>
            - Store and manage the follow relationships between participants
        </td>
        <td>
            - Participant (both the requester and the requested)<br>
            - MoodEvent (from US 04, if needed to fetch most recent)<br>
            - Database / Storage (to persist follow relationships)
        </td>
    </tr>
</table>
<table>
    <tr>
        <th colspan="2">MoodFollowingList</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Retrieve the most recent mood events from participants that the user is permitted to follow (US 05.03.01)<br>
            - Sort the retrieved mood events in reverse chronological order<br>
            - Reuse existing filters (RecentWeekFilter, EmotionalStateFilter, ReasonTextFilter) from US 04 to narrow displayed events (US 05.04.01, 05.05.01, 05.06.01)<br>
            - Provide the final list of mood events to the viewing participant
        </td>
        <td>
            - FollowManager (to determine which participants can be followed)<br>
            - MoodEvent (from US 04)<br>
            - RecentWeekFilter, EmotionalStateFilter, ReasonTextFilter (reused from US 04)
        </td>
    </tr>
</table>

## US 06

<table>
    <tr>
        <th colspan="2">LocationAttacher</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Retrieve the participant’s current location using GPS<br>
            - Allow participants to attach or skip attaching the location to a mood event<br>
            - Store location data (latitude and longitude) within the mood event
        </td>
        <td>
            - MoodEvent (to store location data, from US 04)<br>
            - - Utility to retrieve current location<br>
            - Participant (to associate mood events with the user, from US 05)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">MoodHistoryMapViewer</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Display a map of mood events from the filtered mood history list that have locations<br>
            - Represent mood events with markers/icons that depict emotional states<br>
            - Update the map dynamically based on filters applied to mood history
        </td>
        <td>
            - MoodHistory (to supply filtered mood events, from US 04)<br>
            - MoodEvent (to provide emotional state and location data, from US 04)<br>
            - MapService (to render the map and place markers)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">MoodFollowingMapViewer</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Display a map of mood events from the filtered mood following list that have locations<br>
            - Show emotional states and usernames of participants on the map<br>
            - Update the map view dynamically when filters are applied to the following list
        </td>
        <td>
            - MoodFollowingList (to supply mood events from followed participants, from US 05)<br>
            - MoodEvent (to provide emotional state, location, and username data, from US 04)<br>
            - MapService (to display the map and associated mood events)
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">NearbyMoodMapViewer</th>
    </tr>
    <tr>
        <th>Responsibilities</th>
        <th>Collaborators</th>
    </tr>
    <tr>
        <td>
            - Display a map of the most recent mood event from each participant if the event has a location within 5 km of the current location<br>
            - Filter mood events based on proximity to the participant’s current location<br>
            - Represent emotional states on the map for visualization
        </td>
        <td>
            - Participant (to provide access to the most recent mood events, from US 05)<br>
            - MoodEvent (to supply emotional state and location data, from US 04)<br>
            - Utility to retrieve the participant’s current location<br>
            - MapService (to render the map with proximity-filtered mood events)
        </td>
    </tr>
</table>


## US 07
<table> <tr> <th colspan="2">OfflineMoodEventSync</th> </tr> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td> - Handle adding, editing, and deleting mood events while offline<br> - Store offline changes locally in a queue or cache<br> - Detect when connectivity is restored and trigger synchronization </td> <td> - MoodEventManager (from US 01) (to manage event creation, updates, and deletion)<br> - LocalStorageHandler (from US 07) (to store offline changes temporarily)<br> - SyncManager (from US 07) (to handle synchronization once online) </td> </tr> </table> <table> <tr> <th colspan="2">LocalStorageHandler</th> </tr> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td> - Store mood events locally when offline<br> - Retrieve locally stored events when needed<br> - Clear stored events once successfully synced to the database </td> <td> - OfflineMoodEventSync (from US 07) (to store and retrieve offline data)<br> - MoodEventRepository (from US 04) (to persist data once online) </td> </tr> </table> <table> <tr> <th colspan="2">SyncManager</th> </tr> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td> - Detect network connectivity changes<br> - Sync all offline mood events (additions, edits, deletions) once online<br> - Resolve conflicts if the same mood event was modified both online and offline </td> <td> - OfflineMoodEventSync (from US 07) (to get pending changes for synchronization)<br> - MoodEventDataHandler (from US 01) (to push changes to the database)<br> - NetworkMonitor (from US 07) (to detect when connectivity is restored) </td> </tr> </table> <table> <tr> <th colspan="2">NetworkMonitor</th> </tr> <tr> <th>Responsibilities</th> <th>Collaborators</th> </tr> <tr> <td> - Continuously check internet connectivity status<br> - Notify SyncManager when the user goes online<br> - Prevent sync failures due to unstable connections </td> <td> - SyncManager (from US 07) (to notify when online status changes)<br> - OfflineMoodEventSync (from US 07) (to pause/resume offline operations accordingly) </td> </tr> </table>