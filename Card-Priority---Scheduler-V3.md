> WIP

Anki Scheduler version 3 was completely re-written. That is, it's not based on older Schedulers.  
With that, add-ons can't modify the Scheduling time directly anymore.  

Anki provides a way for final users to do that, regardless of Add-ons.  
This is described at: https://faqs.ankiweb.net/the-2021-scheduler.html  

With this restriction, the integration with **Card Priority** add-on is different from before.  
For this Scheduler, the add-on can't set the _next intervals_ anymore.  
Instead of that, the add-on provides a variable that can be used in the script mentioned above: `card_multiplier`.  


## How does it work

... TODO