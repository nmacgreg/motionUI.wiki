In the early inception, we've implemented only a First-In-First-Out (FIFO) system that stack links to the videos into a Redis queue, in the order they're generated,  via a script running on Archie, called from "motion" when each video file is created.  The "main.py" webapp only functions linearly through the Redis queue, letting me watch the videos in the order they were created, and necessarily destroying the list in the process.   "main.py" also contains a function "add_tag" which will dynamically create new lists in Redis, where values are going to be the same URLs to the video files, but this is unused and untested. 

The original concept was to "present an organized way to view and apply tags to the videos".  Let's flesh that out a little!

The existing system is good for blowing through a queue of videos, but it's a one-shot affair - after viewing a video & pressing "Review Complete", the entry in the Redis queue is removed (via lpop), so there's no way to go back to a particular video.  I originally imagined that the UI would present a list of available videos, with several ways to navigate through them.

* a time-oriented list - I suggest a timeline with dots indicating where videos exist
* a tag-oriented list: 
    * The UI also presents a list of all possible tags.
    * You can add a tag to a video
    * You can see which tags have been applied to the current video  
    * You can also use tags to see a filtered list of videos with that tag,  still organized on the timeline

So... gitops  is remarkably bad at describing a large concept that's going to result in a lot of issues. Maybe I'm holding it wrong?