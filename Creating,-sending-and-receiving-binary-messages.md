To send a binary frame, first create a BMSByte with the ObjectMapper, giving it the data you want to send.

    BMSByte bytes = ObjectMapper.BMSByte(1, "a string", 2.0f);

Then create the Frame.Binary object and send it

    int MY_GROUP_ID = MessageGroupIds.START_OF_GENERIC_IDS + 1;
    ulong timestep = 1;
    bool isTcpClient = true;
    bool isTcp = true;
    Binary bin = new Binary(timestep, isTcpClient, bytes, Receivers.Target, MY_GROUP_ID, isTcp);
    client.Send(bin);
                    

 Upon receiving the data, it is possible to get the data like this: 

    server.binaryMessageReceived += (player, msg, sender) =>
    {
        if (msg.GroupId == MessageGroupIds.START_OF_GENERIC_IDS + 1)
            {
                int number = (int)ObjectMapper.Instance.MapBasicType(typeof(int), msg.StreamData);
                string text = (string)ObjectMapper.Instance.MapBasicType(typeof(string), msg.StreamData);
                float f = (float)ObjectMapper.Instance.MapBasicType(typeof(float), msg.StreamData);
            }
       };
    }

Note: you can replace server with client and vice versa, both TCP/UDPServer and -Client have the binaryMessageReceived event.