# Cinema Booking

An Android app, written in Kotlin, to browse the films showing at a cinema and choose seats. Built as a mobile development assignment in April 2024.

<p>
  <img src="https://github.com/Renandorset/68902Assign2/assets/144677047/966039fa-ada4-4772-b651-7004752cc264" alt="Cinema Booking screenshot 1" width="220">
  <img src="https://github.com/Renandorset/68902Assign2/assets/144677047/c24a945e-0ebd-4415-af52-0c752f890550" alt="Cinema Booking screenshot 2" width="220">
  <img src="https://github.com/Renandorset/68902Assign2/assets/144677047/20f3e707-48c5-4f70-8174-039b7a3bafd2" alt="Cinema Booking screenshot 3" width="220">
  <img src="https://github.com/Renandorset/68902Assign2/assets/144677047/1479b0a6-a911-4551-bbfd-9fa886f9ce99" alt="Cinema Booking screenshot 4" width="220">
</p>

## What it does

- Lists films with their poster and age rating.
- Opens a film to show its description, cast and rating.
- Adds and removes seats, and updates the number of seats left.
- Turns off the buttons when no seats are left or none are selected, so an invalid booking can't be made.

The films are sample data inside the app, and the seats left are random each time it starts.

## Tech stack

- Kotlin, Android Views with View Binding
- RecyclerView for the film list
- Glide for loading posters

## What I learned

The hardest part was managing the film data. The app first gave errors when someone selected seats that weren't available. Fixing that taught me to keep the selected seats and the seats left in step.

## Run it locally

Open the `RenanBarbosa68902` folder in Android Studio and run it on an emulator or a phone with Android 7.0 or newer.
