Jorge, can you elaborate about what you mean in the [requirements](https://github.com/antimeme/rotpi/wiki/1.-Requirements) page by configuration in terms of both the client and the server. What type of things do you think will need to be configured? Also, I'm not very knowledgeable about XML; what do you think about using JSON instead? (it strives to be human-readable)

Mike, I'm sure that there are going to be certain properties in your client that you want to configure, like text color. You shouldn't hardwire that into the code. The client's code should read the configuration file for the RGB value of the text color. Likewise, there are going to be certain properties in the server (like turning on or off logging) that you want to configure from a file.

I'm OK with JSON. Here is an example of JSON versus XML:

    JSON:

    {
    "person": {
    "age": "12",
    "name": "Danielle"
    }
    }

    XML:

    <person>
    <age>12</age>
    <name>Danielle</name>
    </person>