Initially we had a number of tasks we wanted to complete for the alpha as [listed](https://github.com/OwlNavi/345_app/wiki/Aim-for-alpha#tasks). As we progressed with the production of our application we ran into issues implementing some of the tasks.

## Tasks
Was our most successful implementation. Tasks are displayed in a RecyclerView and are clickable. Each task has a name, description and time associated with it. This implemented using revised code from a [tutorial](https://www.androidhive.info/2016/01/android-working-with-recycler-view/). Clicking the task currently will change the colour which is the bases for our traffic light colour coded task list. We were also able to write and read from the SQLite database, therefore, our data is persistent.

Progression regarding tasks will be to at run-time, add and remove tasks as well as reorganizing completed tasks vs uncompleted as specific in our [features list](https://github.com/OwlNavi/345_app/wiki/Features).

## Basic avatar
This was in comparison a challenge to implement. Initially, the avatar was a collection of ImageViews which would link to the main_activity(home page). This worked well, clicking the avatar would take the user to the avatar_home activity where the avatar image would be larger with a horizontal RecyclerView at the bottom. The complication regarding this was that any changes which occurred on the avatar_home activity was not persistent and was not reflected back the activity_main home page.      


   