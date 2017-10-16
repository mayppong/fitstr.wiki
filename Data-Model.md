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
mix phx.gen.html Activities.Exercises Movement movements --web Activities.Exercises \
  parent_id:references:movements name:string description:text creator_id:references:users
mix phx.gen.json Activities.Exercises Movement movements --web API.V1.Activities.Exercises --no-context --no-schema \
  parent_id:references:movements name:string description:text creator_id:references:users

mix phx.gen.html Activities.Exercises Workout workouts --web Activities.Exercises \
  parent_id:references:workouts name:string description:text creator_id:references:users \
  interval:decimal round:integer time:decimal \
  note:text
mix phx.gen.json Activities.Exercises Workout workouts --web API.V1.Activities.Exercises --no-context --no-schema \
  parent_id:references:workouts name:string description:text creator_id:references:users \
  interval:decimal round:integer time:decimal \
  note:text

mix phx.gen.context Activities.Exercises WorkoutMovement workout_movements \
  workout_id:references:workouts movement_id:references:movements order:integer \
  distance:decimal energy:decimal interval:decimal repetition:decimal time:decimal weight:decimal

# mix phx.gen.html Activities Lifestyle lifestyles \ # ["drink water", "sleep", "meditate", "mobilize"]
#  name:string description:text creator_id:references:users
# mix phx.gen.html Activities Diet diets
# mix phx.gen.html Activities Sport sports
```


## Journal
The Journal context is the tracking system. The context models the performance of the activities at a specific point in time.

```
# mix phx.gen.html Journals ActivityJournal journal_activities --web Journals \
#   user_id:references:users \
#   journal_type:string journal_id:integer \ # polymorphism into one of the other activity-specific journal
#   note:text

mix phx.gen.html Journals Workout journal_workouts --web Journals \
  parent_id:references:journal_workouts \
  user_id:references:users \
  workout_id:references:workouts \
  interval:decimal round:decimal repetition:integer time:decimal \
  note:text
mix phx.gen.json Journals Workout journal_workouts --web API.V1.Journals --no-context --no-schema \
  parent_id:references:journal_workouts \
  user_id:references:users \
  workout_id:references:workouts \
  interval:decimal round:decimal repetition:integer time:decimal \
  note:text

mix phx.gen.html Journals Movement journal_movements --web Journals \
  user_id:references:users \
  journal_workout_id:references:journal_workouts \
  workout_movement_id:references:workout_movements \
  movement_id:references:movements \
  distance:decimal energy:decimal interval:decimal repetition:decimal time:decimal weight:decimal \
  note:text
mix phx.gen.json Journals Movement journal_movements --web API.V1.Journals --no-context --no-schema \
  user_id:references:users \
  journal_workout_id:references:journal_workouts \
  workout_movement_id:references:workout_movements \
  movement_id:references:movements \
  distance:decimal energy:decimal interval:decimal repetition:decimal time:decimal weight:decimal \
  note:text

# mix phx.gen.html Journals Lifestyle journal_lifestyles --web Journals \
#  user_id:references:users
#  lifestyle_id:referense:lifestyles
# mix.phx.gen.html Journals Diet journal_diets --web Journals
# mix.phx.gen.html Journals Sport journal_sports --web Journals
```


## Programs
This program context is only currently in design stage and there's no schedule for development yet. The context is meant to allow activities to be scheduled. This allows users to plan their exercise in advance, and allow system to provide further functionalities such as displaying the right workout journal form at the right time, or provide analytic reports between planned vs. journaled.

```
mix phx.gen.html Programs \
  assignee_id:references:users \
  schedule_at:date
  creator_id:references:users
```
