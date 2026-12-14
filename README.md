# STA-145-Final-Project
My replication package for my STA-145 Final Project. We know that all songs are different amounts of time and each song contains a variation of the number of lyrics. But some songs may have a longer chorus, so it isn't obvious whether the number of lyrics affects the length of a song. Therefore I examine whether the number of lyrics is related to song length among the top 30 songs in 4 genres of music using a linear regression test. 
# Instructions
To access and utilize the script, open the "edwardv3-final_project.R" file, which contains the code for my project. To access the dataset, open the "data.csv" file.
# Data
I collected all of my data based on the top 30 songs in the past year in 4 different genres. These genres are R&B, country, pop, and musical theater. I used spotify, google and other music platforms to gather my data. The concepts I measured were the song length and number of lyrics in a song.
# Operationalization
In order to Operationalization the length of the song, I went onto Spotify and took down the length of the song 
To Operationalization if the number of lyrics affects the length of the song I went onto sporty and counted the number of lyrics in a song. 
The p-value I found was 1.93e-05 *** which is below 0.05 so this shows there is a statistically significant positive linear relationship between song length and lyric count. The relationship is positive so longer songs will have more lyrics. For every 1 second increase in the length of the song, the number of lyrics would increase by 0.82 words. Interpreting the intercept if the length were 0 the model predicts the lyric count would be about 188.16. The standard deviation average song number of words in a song is 366 and most have somewhere between 135 and 597 words (roughly 366 - 231 and 366 + 231). We would reject the null hypothesis so we found that there is enough statistical evidence to show that there is a linear relationship between the two variables. 
