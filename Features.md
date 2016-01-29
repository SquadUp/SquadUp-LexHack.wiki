# Service Priority
[ ] Authentication
[ ] User::Identity
[ ] Squad::Identity
[ ] Squad::Membership
[ ] Event::Identity
[ ] User::Location
[ ] Event::Time
[ ] Event::Squad_Membership
[ ] Event::User_Membership
[ ] Car::Identity
[ ] Car::Rides
[ ] Poll::Identity
[ ] Poll::Options
[ ] Poll:Votes
[ ] Payments::Identity

# Services
- Authentication
  - user::[{}]
    - user_id
    - access_token
    - expires_on
- User::Identity
  - user::{}
    - first_name
    - last_name
    - email
    - avatar_uri
- User::Location
  - user::{}
    - current_location_id
  - user::[{}]
    - name
    - latitude
    - longitude
- Car::Identity
  - car::{}
    - owner_user_id
    - name
    - seats
- Car::Rides
  - car::[{}]
    - request_user_id
    - event_id
    - status(0[denied] || 1[accepted])
- Squad::Identity
  - squad::{}
    - name
    - description
    - avatar_uri
- Squad::Membership
  - squad::[{}]
    - user_id
    - permission(Admin || Member)
- Poll::Identity
  - poll::{}
    - squad_id
    - title
    - question
    - type(Checkbox || Radio_Button || Open_Response)
- Poll::Options
  - poll::[{}]
    - poll_id
    - text
- Poll:Votes
  - poll::[{}]
    - poll_id
    - poll_option_id
    - user_id
- Event::Identity
  - event::{}
    - name
    - location
- Event::Time
  - event::{}
    - current_time_id(-1 if not determined)
  - event::[{}]
    - start_time
    - end_time
- Event::Squad_Membership
  - event:[{}]
    - squad_id
- Event::User_Membership
  - event:[{}]
    - user_id
    - car_id(-1 if not determined)
- Payments::Identity
  - payment::{}
    - to_user_id
    - from_user_id
    - amount
    - status(0[not payed] || 1[payed])
