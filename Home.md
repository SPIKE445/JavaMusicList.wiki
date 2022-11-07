# CW1 Assessment: Testing by Keegan De souza

## Introduction
This wiki page has been created to introduce my new basic console application via the help of java in visual studio code.

## Song List App
This basic console application has been created to imitate popular streaming services such as Spotify, tidal and amazon music. Where this song list application can store multiple unique songs in the form of Song title, artist name and their streamed play count.
  
## Main Features
The application has the following features:
1.The user can add multiple new unique songs to the list. 
2.The user can remove the new unique songs from the lists. 
3.The user can print all the lists of songs stored in the console application.
4.The user can print a list of the unique songs based on the number of plays that the user has entered.
5.The user can quite the console application once the quite code has been executed.

## Testing
Insert sufficient screen shots to illustrate that all the features work.

### Main Menu
![Main Menu Screenshot](https://github.com/SPIKE445/JavaMusicList/blob/main/Images/Mainmenu.png)

### Main Menu Print All Songs
![Print All Songs Screenshot](https://github.com/SPIKE445/JavaMusicList/blob/main/Images/Printallsongs.png)

### Add Song
![Add Song Screenshot](https://github.com/SPIKE445/JavaMusicList/blob/main/Images/Addsongs.png)

### Delete Song
![Delete Song Screenshot](https://github.com/SPIKE445/JavaMusicList/blob/main/Images/Deletesongs.png)

### Print Top Songs
![Print Top Songs Screenshot](https://github.com/SPIKE445/JavaMusicList/blob/main/Images/Printtopsongs.png)

### Black Box Tests on Menu Choice

You need to test all the valid choices in the menu such as 1 to 5 and a values < 1 and > 5, and
a value that is not a valid integer.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Add Song Called | Add Song called | ok |
| Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok |
| Menu Choice | choice = 3 | Print All Song Called | Print All called | ok |
| Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok |
| Menu Choice | choice = 5 | Quit App | Quit App | ok |
| Menu Choice | choice = 0 | Error Message | Error Message | and try again |
| Menu Choice | choice = 6 | Error Message | Error Message | and try again |
| Menu Choice | choice = "one" | Error Message | Error Message | and try again |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | title="Title"<br/>artist="Artist"<br/>plays=99999 | Song added |Song added  |OK  |

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | id = 3 | Song 3 removed |Song 3 removed  |OK  |
| Remove Song | id = 33 | Error Message |Error Message  |OK  |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=3 | 10 Songs Printed |   |   |
| Print Top Songs | plays = 1,000,000 | 2 Songs Printed |2 Songs Printed   |OK   |
| Print Top Songs | plays = 0 | 10 Songs Printed |10 Songs Printed   |OK   |
| Print Top Songs | plays = 1,000,000,000 | 0 Songs Printed |0 Songs Printed   |Error message popups|

## Evaluation
The student should add five limitations or useful extensions that could be added to the application

1. Improvements 1 that I could have tried is to add numbers next to the song lists making it easier to id songs based on the number.
2. Improvement 2 that I could have done is make the arraylist look cleaner while it prints the lists of songs. 
3. Improvement 3 that I could have added is group the artists name and its songs as multiple songs could be added they should also be viewed together if 
   searched.
4. limitation 4 add GUI if possible and make it look cleaner.
5. Improvement 5 would be to represent the music list in an descending order specifically based on their playcount.

