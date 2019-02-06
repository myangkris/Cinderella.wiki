# Introduction

Cinderella is a public laundry of our district, the app/website with the same name is designed to help our users to have the best experience in clothes washing. By using our app, users can easily reserve a washing machine to their daily laundry with complete notice.

# High Level API Designs

## Washing & Reminding

Once a user starts the washing machine, a timer will be started (usually 40 min) and start to count down. Meanwhile, a transaction of the cost of this washing will apply on his/her account ($2 each time).  When the washing is about or already completed, a reminder will be sent to the user's app/email for picking up. 

# Database Level Designs

There are 4 entities in the DB design. They are: user, manager, washmachine, and site. Please see the Cinderella\docs\Database\CinderellaEERv1 and v4 for the details.
