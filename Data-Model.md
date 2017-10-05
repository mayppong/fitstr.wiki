To help put down the thoughts on data modelling, the generator command was quite helpful. Here, outline the data model for Fitstr application.

## User Account Profile
Accounts context has User as its primary model. From User, it's possible to extend support for various social-media profiles, or Fitstr-based profile can be attached.

```
mix phx.gen.html Accounts User users \
  handler:string:unique email:string:unique hashed_password:string
mix phx.gen.html Accounts Profile user_profiles \
  user_id:references:users source:string
```



## Activities
Activities context is used for modelling data points that could be tracked. Starting with individual movements that can then be composed together into a workout. The workout concept takes the activities further to allow use case as a sort of template or a goal. This lets users compare between the workout that's been created against the performance collected in the Journal context and see their progress overtime relative to the workout goal.

Eventually, the context can add other activities to track such as drinking water, sleep, step counts, diet, or sport.

```
mix phx.gen.html Activities Movement movements \
  parent_id:references:movements name:string description:text creator_id:references:users
mix phx.gen.html Activities Workout workouts \
  parent_id:references:workouts name:string description:text creator_id:references:users \
  distance:float repetition:integer round:integer time:integer weight:float
mix phx.gen.context Activities WorkoutMovement workout_movements \
  workout_id:refereces:workouts movement_id:references:movements order:integer \
  distance:float repetition:integer round:integer time:integer weight:float
# mix phx.gen.html Activities Lifestyle lifestyles \ # ["drink water", "sleep", "meditate", "mobilize"]
  name:string description:text creator_id:references:users
# mix phx.gen.html Activities Diet diets
# mix phx.gen.html Activities Sport sports
```


## Journal
The Journal context is the tracking system. The context models the performance of the activities at a specific point in time.

```
mix phx.gen.html Journals ActivityJournal activity_journals \
  user_id:references:users \
  journal_type:string \ # need index
  journal_id:integer \ # need index
  note:text
mix phx.gen.html Journals WorkoutJournal workout_journals \
  user_id:references:users \
  workout_id:refereces:workouts \
  distance:float repetition:integer round:integer time:integer weight:float \
  note:text
mix phx.gen.html Journals MovementJournal movement_journals \
  user_id:references:users \
  workout_journal_id:references:workout_journals \
  movement_id:references:movements \
  distance:float repetition:integer round:integer time:integer weight:float \
  note:text
mix phx.gen.html Journals LifestyleJournal lifestyle_journals \
  user_id:references:users
  lifestyle_id:referense:lifestyles
# mix.phx.gen.html Journals DietJournal diet_journals
# mix.phx.gen.html Journals SportJournal sport_journals
```


## Programs
This program context is only currently in design stage but there's no schedule for development yet. The context is meant to allow activities to be scheduled. This allows users to plan their exercise in advance, and allow system to provide further functionalities such as displaying the right workout journal form at the right time, or provide analytic reports between planned vs. journaled.

```
mix phx.gen.html Programs \
  assignee_id:references:users \
  schedule_at:date
  creator_id:references:users
```

