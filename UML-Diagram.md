```mermaid
classDiagram
    class MoodEvent {
        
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