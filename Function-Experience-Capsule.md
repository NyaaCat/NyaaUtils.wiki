## Experience Capsule
Experience capsule allow players to store their experience into items and retrieve the exp later.

## Configuration
In main config file, specify what item can be used to store exp

    expCapsuleType: 'EXP_BOTTLE'

## Commands
Show how much exp you have:

    /nu expcap store

Store exp into item (while holding one item of specified capsule type):

    /nu expcap store <amount>

Retrieve stored exp (while holding a valid capsule):

    /nu expcap restore <amount>

Note that experience capsules are not "protected".
If you throw the experience bottle capsule or feed the fish capsule to your cat,
the experience stored will vanish.


