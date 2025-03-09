```mermaid
classDiagram

    EmotionalState --> MoodEvent
    SocialSituation --> MoodEvent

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
        +toString()
        +generateGeoInfo()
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
        NONE
        ALONE
        WITH_ONE_OTHER_PERSON
        WITH_TWO_TO_SEVERAL_PEOPLE
        WITH_FAMILY
        WITH_FRIENDS
        WITH_COWORKERS
        WITH_STRANGERS

        +toString()
        -capitalizeFully()
    }

    class Participant {

    }

    class MoodEventRepository {

    }

    class ParticipantRepository {

    }

    class FirebaseService {

    }

    class MoodEventArrayAdapter {
        <<Abstract>>
    }

    class HomeMoodEventArrayAdapter {

    }

    class HistoryMoodEventArrayAdapter {

    }

    class EmotionUtils {

    }

    class ImageHandler {

    }

    class LocationHandler {

    }

    ```