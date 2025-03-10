```mermaid
classDiagram
direction TB
    class Visitor {
	    **PK** *uuid id*
    }

    class Item {
	    **PK** BigInt id
	    String name
	    String description
	    String image_url
	    *FK* BigInt room_id
    }

    class ExhibitionsRooms {
	    FK BigInt expo_id
	    FK BigInt room_id
	    Integer order
    }

    class Room {
	    **PK** BigInt id*
	    String name
	    String room_background_url
    }

    class Exhibition {
	    **PK** *BigInt id*
	    date start_date
	    date end_date
	    +clear_room_list()
	    +add_room(room)
	    +get_first_room()
    }

    class ApplicationController {
	    current_visitor()
	    current_exhibition()
    }

    class Visit {
	    **PK** *BigInt id*
	    timestamp started_at
	    timestamp ended_at
	    timestamp last_activity_at
	    *FK* BigInt current_room_id
	    *FK* BigInt exhibition_id
	    *FK* uuid visitor_id
    }

    Visit "n" -- "1" Visitor
    Room "1" -- "n" Visit
    Room "1" -- "n" Item
    Exhibition "1" -- "n" ExhibitionsRooms
    ExhibitionsRooms "n" -- "1" Room
    Exhibition "1" -- "n" Visit
```