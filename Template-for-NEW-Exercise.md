# New Exercise Submission

## Copy this text below and submit as an issue with the tag: **new exercise**
## Any and all accepted exercises get added to the contributors list!
___

```
/*
0 = false
1 = true 
*/

/*====================
EXERCISE TRACKING INFO
======================*/
insert into Tracking values(@ID,
/* boolRepsSets */
1,

/* boolBodyWeight */
0,

/* boolWeights */
1,

/* boolTimer */
0,

/* boolStopwatch */
0,

/* boolDistance */
0
);

/*====================
EXERCISE LOCATION INFO
======================*/
insert into Locations values(@ID, 
/* boolAtGym */
1,

/* boolAtHome */
0,

/* boolOutside */
0
);

/*====================
EXERCISE MUSCLEGROUP INFO
======================*/
insert into MuscleGroups values(@ID, 
/* triceps */
0,

/* pectorals */
0,

/* deltoids */
0,

/* quads */
1,

/* hamstrings */
1,

/* lats */
1,

/* traps */
1, 

/* biceps */
0
);

/*====================
EXERCISE MEDIA INFO
======================*/
insert into Media values(@ID,
/* Youtube */
'https://www.youtube.com/watch?v=op9kVnSso6Q'
);

/*====================
EXERCISE FOREIGN DATA (OPTIONAL)
======================*/
insert into SpanishData values(@ID,
/* spanish name */
'Peso Muerto',

/* spanish Description */
'Text for spanish deadlift here',

/* language name */
'Spanish'
);

/*====================
EXERCISE FOREIGN DATA (OPTIONAL)
======================*/
insert into FrenchData values(@ID,
/* French name */
'Soulev� de Terre',

/* French Description */
'Text for french deadlift here',

/* language name */
'French'
);

/*====================
EXERCISE FOREIGN DATA (OPTIONAL)
======================*/
insert into ForeignData values(@ID,
/*French table name*/
'FrenchData',

/*Spanish table name*/
'SpanishData');

/*====================
EXERCISE TABLE
======================*/
insert into Exercises values(@ID, 
/* Name */
'Deadlift',

/* Description */
'A loaded barbell or bar is lifted off the ground to the level of the hips, torso perpendicular to the floor, before being placed back on the ground. This is one repetition.',

/* Difficulty */
4.25
);
```
___