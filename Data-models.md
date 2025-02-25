```mermaid
classDiagram
direction TB
    class Room {
	    **PK** BigInt id*
	    String name
            Url room_background_url
	    *FK* bigint prev_room_id
	    *FK* bigint next_room_id
	    +SetNextRoom()
    }
    class Item {
	    **PK** BigInt id
	    String name
	    String description
	    Url image_url
	    *FK* BigInt room_id
    }

    Room "n" -- "1" Item


```