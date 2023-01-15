**Problem**: Characters that get encoded have % and + signs in them, so although this helps with % and + characters in a string, it also doesn't decode things like %20 (space) because you are taking out the percent before decoding.

**Solution**: A solution is to replace %2B (+) and %25 (%) instead.