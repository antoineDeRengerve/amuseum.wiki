```mermaid
classDiagram
direction TB
    class Visitor {
	    **PK** *uuid id*
            +create_visit
            +current_visit
            +current_room
    }

    class Visit {
	    **PK** *BigInt id*
	    timestamp started_at
	    timestamp ended_at
	    timestamp last_activity_at
	    *FK* BigInt current_room_id
	    *FK* uuid visitor_id
            +move_to_room(room)
            +end_visit
    }

    class Item {
	    **PK** BigInt id
	    String name
	    String description
	    String image_url
	    *FK* BigInt room_id
    }

    class Room {
	    **PK** BigInt id*
	    String name
	    String room_background_url
	    *FK* bigint prev_room_id
	    *FK* bigint next_room_id
	    +set_next_room(room)
    }

    Room "n" -- "1" Item
    Visitor "1" -- "n" Visit
    Room "1" -- "n" Visit

```