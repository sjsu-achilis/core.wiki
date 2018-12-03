## Sign up and initial Form services
1. /is_uid_available : Use this api to check if a userid can be used to register
2. /login_info - POST : use this api to signup a user
3. /get_sports : use this api to get the available sports to choose from
4. /register_user_info: use this to register user info data after signup
5. /get_questions: use this to get question forms
6. /save_response: use this to save response to questionaire
7. /get_coach_types: use this when coaches signup
8. /get_athelete_ids: use this to get athletes from the same org
9. /register_coach_student: register coaches mapped to students
10. /get_athletes_for_coach: get the athelete ids for coaches

## Profile View and edit profile services
1. /update_user_info: use this to update user info data
2. /get_user_info -POST and GET : use POST to login and get user info data, use GET to get data after login
3. /edit_qstn_response: use this to edit questionire data
4. /get_device_key: use this to get the device key from userid
5. /get_id_from_device_key: use this to get userid from devicekey

## Save events, view them. Messaging
1. /post_event: use this to register a calander event
2. /get_event: use this to get saved event

## Register and update metrics, session and injury data.
1. /add_day_data: used to add aggregate body data
2. /get_session_questions: get the questions to ask after training session
3. /register_session_info: register training info data
4. /update_session_info: update the session information
5. /register_injury: used to register injury

## View analytics
1. /get_injury_history: use this to get injury analytics
2. /get_daily_health_data: use this to get daily health aggregate analytics
3. /get_session_info: use this to get session analytics for a period
4. /get_forecast: Use this to forecast athlete acwr for next 7 days