Welcome to the RockPaperScissors wiki!

## Message Types

***

ADD_USERS - send all connected users to newcome user.   

    {
        'content_type': 'ADD_USERS',
        'users': [
            {
                 'id': int,
                 'username': str,
                 'status': 'Active'|'In Game'|'Offline'
            }
        ]
    }



***

NEW_USER - send to all connected users with newcome user data.   

    {
        'content_type': 'NEW_USER',
        'user': [
            {'id': int,
            'username': str,
            'status': 'Active'|'In Game'|'Offline'}
        ]
    }

***

RM_USER - send to all users, with leave user data.   

    {
        'content_type': 'RM_USER',
        'user': [
            {'id': int,
            'username': str,
            'status': 'Active'|'In Game'|'Offline'}
        ]
    }

***

INVITE_USER - send to personal user.   

    {
        'content_type': 'INVITE_USER',
        'host_id': int,
        'guest_id': int
    }


***
ROOM_AWAIT - send to invited (guest) user.

    {
        'content_type': 'ROOM_AWAIT',
        'host_username': str,
        'host_username': int,
        'room_id': str,  
    }


***

ROOM_ACCEPT - sent to backend to start game. Cause start a game.

    { 
        'room_id': str, 
    }

***
CLOSE_ROOM - sent to backend to close room. 

    {
        'content_type': 'CLOSE_ROOM',
        'room_id': str,  
    }


***


ROOM_CLOSED - sent to room host. Inflict to close room on reject or time expire. 

    {
        'content_type': 'ROOM_CLOSED',
        'room_id': str,  
    }

