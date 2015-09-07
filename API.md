base uri:
注册登陆相关:
1./auth/reg

        ('email') must have
        ('username') must have
        ('password') must have
        ('mobile') must have
        ("role") optional
                'User' normal 
                'Administrator' teacher


2./auth/email_login

        email must have
        password must have
3./auth/username_login
        username must have
        password must have

3./auth/token basic auth

        return token

群组相关:
1.create group
/class/create

        name = json_data.get('name')-----name
        portrait = json_data.get('portrait')-----portrait
       # number = json_data.get('number')------
        create_user_id = g.current_user.id
        creat_datetime = json_data.get('datetime')------datetime
        introduce = json_data.get('introduce')------introduce

2.search group
/class/search

    id name in parampter
    

/class/enroll/< id>
return 

        'status':200,
        'message':'have send to admin'

        'status':400,
        'message':'send failed'

        'status':401,
        'message':'not this class'
        
/class/confirm

    class_id = request.get_json()['class_id']
    userid = request.get_json()['user_id']
    then send to user to notify
                     client.message_system_publish(
                    from_user_id=g.current_user.id,
                    to_user_id=userid,
                    object_name='RC:TxtMsg',
                    content=json.dumps({"content":"confirm"}),
                    push_content='confirm',
                    push_data='confirm')