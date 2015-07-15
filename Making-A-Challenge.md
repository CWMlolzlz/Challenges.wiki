# Making A Challenge

This is a walkthrough of how to make your own challenges for the mod.

## Creating the File

1. Navigate to ...\Steam\steamapps\common\Cities_Skylines\Challenges
2. Create an empty file with the file extension '.xml'
3. Open the file

## Formatting

Challenge files are written using XML. If you haven't used XML files before I would suggest reading up about it [here](http://www.w3schools.com/xml/xml_syntax.asp)

All challenges are to be placed within the <challengelist> and </challengelist> tags. Challenges placed outside of these will not be read.

Each challenge begins with a <challenge> tag and is closed with a </challenge> tag.
The <challenge> tag itself requires two attributes and has some additional options.
It must contain a
name - The name of the challenge
desc - The description of the challenge
There are also options of using
failTolerance - The number of goals the player can fail before the entire challenge fails. To make a challenge difficult set this to 0. By default its value is 0
passTolerance - The number of goals the player need to pass before the entire challenge is completed. By default its value is the number of goals defined in the challenge

Now comes the fun part

Within your created challenge tags you can now define the goals to complete the challenge.
The tag used is simply <goal/> and there are 5 attributes that must all be defined.
name - The name of the resource/stats
passValue - The value the resource must get to to be considered as a pass
failValue - The value the resource must get to to be considered as a fail
passOnce - Whether or not the player only needs to pass this once. Use either "true" or "false"
failOnce- Whether or not the player only needs to fail this once. Use either "true" or "false"

You can then define as many goals as you would like.

Tips
If you want to create a goal that the player is not allowed to fail, firstly make the failTolerance of the whole challenge 0, and the goal itself to have the tag " failOnce='true' ". This means that once the player fails this goal. It will stayed failed for the rest of the challenge.

List of currently supported resources/stats
These are case-sensitive

- Cash
- Income
- Population

- Crime Rate
- Land Value
- Unemployment

- Happiness
- Residential Happiness
- Comercial Happiness
- Industry Happiness
- Office Happiness