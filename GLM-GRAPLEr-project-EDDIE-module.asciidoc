#Modeling Climate Change Effects on Lakes Using Distributed Computing Module
#This module was initially developed by Carey, C.C., S. Aditya, K. Subratie, and R. Figueiredo. 29 September 2015. 
#Project EDDIE: Modeling Climate Change Effects on Lakes Using Distributed Computing. Project EDDIE Module 4, Version 1. http://cemast.illinoisstate.edu/data-for-students/modules/lake-modeling.shtml. 
#Module development was supported by NSF DEB 1245707 and ACI 1234983.


#R code for students to work through the module activities A, B, and C.
#This module consists of 6 objectives. Activity A consists of Objectives 1-4, Activity B consists of Objective 5, and Activity C consists of Objective 6.
#Ths script was modified last by CCC on 29 September 2015

#####################################################################

#ACTIVITY A - OBJECTIVE 1: Download the GLM files and R packages successfully onto your computer.  The example code below is for a Mac operating system, but should work perfectly on a PC- if you're a PC user and having trouble, check the direction of your \ / marks- sometimes this may be different between operating systems. 

install.packages('glmtools', repos=c('http://cran.rstudio.com', 'http://owi.usgs.gov/R')) #you need to be connected to the internet for this step- this step enables you to access the USGS website and download the R packages that allow you to work with GLM in R. Note: if you install this package before Korea, you can skip this step at the GSA workshop.

library(glmtools) #load the two packages that you need to run GLM and manipulate its output
#note: you may get lots of output messages at this step- if this worked successfully, you should read: "This information is preliminary or provisional and is subject to revision. It is being provided to meet the need for timely best science. The information has not received final approval by the U.S. Geological Survey (USGS) and is provided on the condition that neither the USGS nor the U.S. Government shall be held liable for any damages resulting from the authorized or unauthorized use of the information. Although this software program has been used by the USGS, no warranty, expressed or implied, is made by the USGS or the U.S. Government as to the accuracy and functioning of the program and related program material nor shall the fact of distribution constitute any such warranty, and no responsibility is assumed by the USGS in connection therewith".

library(GLMr) #if this worked, you should be able to successfully get GLMr to load without any error messages.

glm_version() #see what version of GLM you are running- should be at least v.2.x.x, *not* v.1.4

#CONGRATS! You've now succesfully loaded GLM onto your computer!

#####################################################################

#ACTIVITY A - OBJECTIVE 2: Now, we need to migrate the example files that come with your downloaded GLM files onto a new directory on your computer.

nml_template_path() #this should give you a path that tells you where the example GLM nml file is. On my computer, it is "/Library/Frameworks/R.framework/Versions/3.1/Resources/library/GLMr/extdata/glm2.nml" but on yours, it may be slightly different. 
#Now, actually go to the folder where that nml file is (for Mac users, you can use Finder's 'Go to folder' feature and paste in the path)

#make a new folder elsewhere on your computer (e.g., your desktop or My Documents or somewhere else). For me, I made a new folder called "GLM" on my desktop. Copy all of the files from the folder into this new folder. This should include "met_hourly.csv" and "glm2.nml".  DO NOT OPEN these files, just copy and paste them into this new folder (and, be sure to keep the original versions in the extdata folder). Once they are copied and pasted safely into this new folder, we'll now need to tell R where these files are. We do that by...

sim_folder<-'/Users/cayelan/Desktop/GLM' #redefine your sim_folder to be this new folder on your computer. For me, it's this path- for everyone else's computer, this will be slightly different.

setwd("/Users/cayelan/Desktop/GLM") #this essentially sets your working directory to this folder so that any new created files end up here.

nml_file<-paste0(sim_folder,"/glm2.nml") #this is defining the nml_file for your simulation to be in the new sim_folder location, not the extdata location

nml<-read_nml(nml_file)  #read in your nml file from your new directory

print(nml) #this shows you what's in your nml file.  This is the 'master script' of the GLM simulation- the nml file tells GLM all of the baseline conditions about your lake, how you are defining parameters, etc. There should be multiple sections, including glm_setup, morphometry, etc.

get_nml_value(nml, 'lake_name') #this command is really useful because it tells you each of the parameters that you are running within your nml file. Here, you're asking what the lake name is in the nml file, but you could also use this to learn what the 'latitude', 'lake_depth', 'num_inflows', etc. is as well. Modify this command to learn where your model lake is located by its latitude and longitude coordinates, the lake's maximum depth, and the number of inflow streams into this lake.

plot_meteo(nml_file) #this plots the meterological input data for the simulation- short wave & long wave radiation, air temp, etc. for the duration of the simulation run. Do these plots look reasonable for the latitude and longitude of your model lake?

#####################################################################

#ACTIVITY A - OBJECTIVE 3: Now, the fun part- we get to run the model and look at output!!

run_glm(sim_folder, verbose=TRUE) #so simple and elegant... if this works, you should see output that says "Simulation begins.." and then shows all the time steps, and at the end, it should say "Run complete"

#go to the sim_folder on your computer- if everything happened correctly, then you should see the addition of new files that were created during the simulation with a very recent date and time stamp, including 'output.nc', 'lake.csv', and 'overflow.csv'. The most important these is the 'output.nc' file, which contains all of the output data from your simulation.

nc_file <- file.path(sim_folder, 'output.nc') #this defines where the output.nc file is for plotting + analysis, setting it now to the same folder as the sim_folder (defined above)

plot_temp(file=nc_file, fig_path=FALSE) #this plots your simulated water temperatures in a heat map, where time is on the x-axis, depth is on the y-axis, and color = temperature. 

#if you want to save this figure while it's still open, use the command: quartz.save("TempFileNameWhatever", type = "pdf", device = dev.cur(), canvas="white").  Note: the file will be saved in your working directory.

######################################################################

#ACTIVITY A - OBJECTIVE 4: Examine how your modeled GLM data compares to the observed field data for your lake.

#Compare the model data to the observed data. Upload the 'field_data.csv' file and put it into your sim folder. Then run:

field_file <- file.path(sim_folder, 'field_data.csv') #define the observed field data

plot_temp_compare(nc_file, field_file) #plot your GLM simulated data vs. the observed data. How do they compare, in terms of water temperature and thermocline depth? The black circles in the observed data represent temperature observations at different depths and times. Because our observed data were collected with high-frequency thermistors on a buoy, there are lots of black circles in the figure.  

#now, let's compare different physical lake characteristics.  To see what metrics we can compare between the observed and simulated data, first:
sim_metrics(with_nml = FALSE) #the option includes "thermo.depth" or the depth of the thermocline, "buoyancy.freq" or buoyancy frequency, an index of thermal stratification, "water.density" and "water.temperature".

compare_to_field(nc_file, field_file, metric="thermo.depth", as_value=TRUE, na.rm=TRUE) #this gives the thermocline depth of the observed and modeled data as output.  Try this for the other metrics as well!

#to make a simple plot of the observed vs. simulated thermocline depths, use this script:
therm_depths <- compare_to_field(nc_file, field_file, metric="thermo.depth", as_value=TRUE, na.rm=TRUE) 
plot(therm_depths$DateTime, therm_depths$obs, type="l", col="blue", ylim=c(0,32), ylab="Thermocline depth in meters")  #this plots DateTime vs. Observed data in blue, with a y-axis set to 0-32 m, and a y-axis label.
lines(therm_depths$DateTime, therm_depths$mod, col="red") #this adds a red line of the modeled thermocline depths
legend("topright",c("Observed", "Modeled"),lty=c(1,1), col=c("blue", "red")) #this adds a legend.

#There are lots of other fun glmtools that you can play with, such as:
get_ice(nc_file)
get_evaporation(nc_file)
#These two commands allow you to explore ice cover and evaporation in your model output.

#############################################################

#ACTIVITY B - OBJECTIVE 5: Using your knowledge of potential climate change, work with a partner to develop a climate change scenario for your model lake, modify the input data accordingly, run the simulation, and analyze the output to determine how this scenario alters lake thermal structure. After you have analyzed the model output, create some figures to present your model simulation and output to the rest of the class.

#To breakdown this objective into a few steps, work with your partner to:

# 1) Develop a climate scenario (it can be for any region!) 
# 2) Create a corresponding meteorological input file. Think through all of the components of the proposed scenario. For example, which of the meteorological variables (air temperature, precipitation, wind, etc.) will be modified and how? Will they be short-term or long-term modifications?
# 3) Run the file and examine how it alters the physical structure of the lake.  How does your climate scenario change the thermal structure of the lake? What does the temperature profile look like?  How does the depth of the thermocline change? How does the timing of stratification and magnitude of evaporation change? 
# 4) Compare the modeled output to the observed. What are the implications for water quality and quantity? 
# 5) Create a few figures to highlight the results of your climate scenario and present them to the rest of the class.

#To this activity, you will need to modify the input meterological data to see the effects on the thermal structure of the lake under different weather scenarios.

#1- practice modifying the glm2.nml file. For example, open the nml file in a text editor, and change the time of the simulation so that it starts on '2000-03-01 00:00:00' and ends on '2000-12-31 00:00:00' (or some other date!).  Plot the altered temperature. Note that GLM (as of this version) does not handle ice well, so starting in the spring and running through the late fall may be the best option.

#2- SOMETHING THAT IS REALLY REALLY IMPORTANT! Opening up the met_hourly.csv file in Excel will unexplicably alter the date/time formatting of the file so that GLM cannot read it.  You'll get an error something like this: "Day 2451545 (2000-01-01) not found".  To get around this error, you need to follow FIVE steps. 

#FIRST, copy and paste an extra version of the met_hourly.csv file in your sim folder so that you have a backup in case of any mistakes. Rename this file something like "met_hourly_UNALTERED.csv" and don't open it or mess with it. 

#SECOND, open the met_hourly.csv file in Excel.  Manipulate the different input meteorological variables how ever you like (the order of the columns doesn't matter- but you can only have one of each variable and they must keep the same header name- i.e., it must always be 'AirTemp', not 'AirTemp+3oC'). When you're done editing the meterological file, highlight the 'time' column in Excel, then click on 'Format Cells', "Number" and then "Custom". In the 'Type' or "Formatting" box, change the default to "YYYY-MM-DD hh:mm:ss" exactly. This is the only time/date format that GLM currently is able to read in. When you click ok, this should change the format of the 'time' column so that it reads: "1999-12-31 00:00:00" with exactly that spacing and punctuation. Save this new file under a different name, following how you've altered it, e.g., "met_hourly_SIMULATEDSUMMERSTORMS.csv" or whatever. Close the csv file, saving your changes.

#THIRD, you've now edited the time/date formatting file in Excel, but that Excel formatting has still altered the underlying structure of the 'time' column, which needs to be fixed in R before GLM can properly read the file. You need to run this code:

metdata <- read.csv("met_hourly_SIMULATEDSUMMERSTORMS.csv", header=TRUE) #or whatever name you have changed the meteorological file to be
metdata$time <-as.POSIXct(strptime(metdata$time, "%Y-%m-%d %H:%M:%S", tz="EST")) #this converts the time column into the proper time/date structure
write.csv(metdata, "met_hourly_SIMULATEDSUMMERSTORMS.csv", row.names=FALSE, quote=FALSE) #this exports the file with the proper formatting- yay!  Now, do NOT open the file in Excel again- otherwise, you'll need to repeat this process before reading the altered met file into GLM.

#FOURTH.  Finally, you need to edit the glm2.nml file to change the name of the input meteorological file before you can see how your altered met data affects the thermal structure of the lake.  In the nml file, scroll down to the meteorology section, and change the 'meteo_fl' parameter to the new met file name "e.g., 'met_hourly_SIMULATEDSUMMERSTORMS.csv'.  Check to make sure that your quotes are correct and match- sometimes the nml default alters the quotes so that the file can't be read in properly. Once you've edited the nml file name, you can always check to make sure that it's correct with the code:

nml<-read_nml(nml_file)  #read in your nml file from your new directory
get_nml_value(nml, 'meteo_fl')

#Now, you can run the model with the new edited nml file, following the instructions above for Objective 3.  How does this change the output thermal structure of the lake? What does the temperature profile look like? When and what is the max/min water temperature? How does the depth of the thermocline change? How does the timing of stratification change? Modify the code above to plot modeled vs. observed thermocline depths, as well as other thermal characteristics.

#####################################################################

#ACTIVITY C - OBJECTIVE 6: GRAPLEr!  The GRAPLEr is an R package that allows you to set up hundreds of GLM simulations with varying input meteorological data and run those simulations efficiently and quickly using distributed computing. The model "jobs" are submitted via a web service to run on computers elsewhere, allowing you to rapidly set up and run hundreds of simulations, access the output, and analyze the data.

# Install and configure GRAPLEr on your computer
install.packages("devtools")
library("devtools")
devtools::install_github("GRAPLE/GRAPLEr") #if this worked correctly, it should read "DONE (GrapleR)

library("bitops")
library("RCurl")#if you have trouble with this step, consider updating R to the most recent version- this seemed to help for me. 
library("GrapleR")#if this loads successfully, you should get a return statement that says, "This information is preliminary or provisional and is subject to revision. It is being provided to meet the need for timely best science."  Woohooo!!!

graplerURL<-"http://graple-service.cloudapp.net"  #web service address for the GRAPLEr. That is the web server address where your modeling job is submitted to.

# First a sanity check to determine if all is well with your GRAPLEr installation:

GrapleCheckService(graplerURL)  # this will print a string that includes “I am alive, and at your service.” if everything went well with your installation.

# We need to set up a new folder (also known as directory) to work from on your computer- this folder will both hold simulations that you set up as well as be the location where model output will be placed after the simulations are run. Repeat the same step that you have done in Objective 1: 

#  1) create a new empty folder (e.g., GLM_GRAPLEr), and copy your met_hourly.csv and glm2.nml files into it from your previous working directory. Note: it's important that ONLY the met_hourly.csv and glm2.nml files are in this directory, and that there are no subdirectories!
# 2) set your simulation folder name and working directory in R

sim_folder<-'/Users/cayelan/Desktop/GLM_GRAPLEr' #Again, this is the path to the new working directory for my Mac- for everyone else's computer, this will be slightly different.
setwd(sim_folder) #this sets your working directory to this folder so that any new created files from the GRAPLEr end up here.

#In Objective 5 above, you designed a climate scenario for one lake and modified the input data manually. But what if you want to repeat this process for hundreds of simulations that all have slightly different input meteorological data? It would not be very efficient to do this by manually editing hundreds of Excel files. Instead, we are going to use the GRAPLEr R package, which helps you set up lots of different simulations via an automated method, submit the jobs, and then receive the output back into your sim_folder, saving you hours of time! 

# To start, let's create a scenario in which we want to examine the effects of altered air temperatures on lakes throughout the year. In Objective 5, you may have done this by setting a constant offset of +2 oC to all of the baseline air temperatures in that year.  But what if you also want to know the effects of a constant offset of +1.96 oC, +1.92 oC, etc. all the way to -2 oC? How do those small changes in the temperature offset alter what happens to the lake over the year?
# To do this, we first need to define a scenario in which we vary air temperatures between -2 oC and +2 oC from the baseline air temperature in the met file for the entire simulation period.  

driverFileName="met_hourly.csv" #this is the met file. If you are using a modified met file from Objective 5, such as "met_hourly_SIMULATEDSUMMERSTORMS.csv", you will need to make sure that you have the right file name here.
parameterName="AirTemp" #for this scenario, we are modifying air temperature. You need to make sure that you exactly match this formatting, which comes from the met file column headers. You could also modify "ShortWave", "LongWave", "RelHum", "WindSpeed", "Rain", or "Snow". Note, however, that it may be difficult to have a negative offset for the light or precipitation data, because that would give you errors- many of the light or precipitation data entries are 0, and you cannot have negative light or precipitation!
startValue=-2  #this is the minimum offset to the baseline air temperature (i.e., we are starting with the baseline temperatures for the entire year, all -2 oC)
endValue=2 #this is the maximum offset to the baseline air temperature (i.e., we are ending with the baseline temperatures for the entire year, all +2 oC)
numberOfIncrements=100 #this is the total number of simulations that will be run in this 'batch'. For us to run 100 simulations, that means that each of the simulations between -2 and +2 oC are separated by an increment of 0.04 (calculated by the maximum offset - the minimum offset, divided by the number of simulations).  Here that = [2-(-2)]/100, or 0.04.  That means that we are going to run simulations with air temperature offsets of -2+0.00, -2+0.04, -2+0.08, ..., -2+3.96, -2+4.00.


expId<-GrapleRunExperimentSweep(graplerURL, sim_folder, driverFileName, parameterName, startValue, endValue, numberOfIncrements) # Now, fire your experiment away! YAY! This will submit a batch of simulations to the GRAPLEr service, and return an "experiment ID" (expId) which you can use to query status and retrieve results.  What you are doing now is sending that 100 simulations to run on other computers elsewhere, vs. running all 100 simulations on your computer. If this worked properly, it should have returned: "Status:{\n  \"response\": \"Job put in the task queue\"\n}" at the very bottom of that output.

# Now, we wait! You can check the status of your experiment by entering the line:

GrapleCheckExperimentCompletion(graplerURL, expId) #you can do this over and over again as needed to check what your simulations are doing.  Ah, the anticipation! Patience.

# This will return one of the following status (curr_status) messages:
# "Job submission to Condor pool in progress" - your simulations are being dispatched to computers across the GRAPLEr infrastructure
# "processing" - your simulations are now queued up and running
# "completed" - your simulations have finished
# You may keep coming back to check the status at your leisure, and continue to use R normally as you wait.

# Once the status is "completed", you can move on to the next step - retrieve results! 
# Note that this step may take a while to prepare the outputs and download them to your computer in a compressed zip folder in your sim_folder.
# Using all of the example files as described above, the compressed output will be about 50-100MB in size- it is dependent on how long your simulated period is, how many depths you simulated, etc.)
GrapleGetExperimentResults(graplerURL, expId)
#If this worked correctly, you should now find a new folder within your sim_folder called "Sims." Within this Sims folder, you'll find separate folders for each of the individual sims- Sim1, Sim2, ... Sim101. Open up the folders to check.

# Let's check a couple of simulation outputs now. Each simulation is in its own folder, under:
# sim_folder/Sims/SimXX/Results (where XX is a number between 1 and 101 in our scenario)

# Let's check simulations 1 and 101 first. All of the simulations will be placed in a separate folder by their simulation number within the zip folder; this command sets the directory for that simulation by appending Sims/Sim1/Results to your sim_folder:
sim_folder_1<-paste(sim_folder,sep='/','Sims','Sim1','Results')
sim_folder_101<-paste(sim_folder,sep='/','Sims','Sim100','Results')

# Here's the nc output files- unlike above, when we were working with just one nc_output file, we now have to give the output file a number in its file name so that we can keep them separate. 
nc_file_1 <- file.path(sim_folder_1, 'output.nc')
nc_file_101 <- file.path(sim_folder_101, 'output.nc')

# Let's plot it:
plot_temp(file=nc_file_1, fig_path=FALSE)
plot_temp(file=nc_file_101, fig_path=FALSE) 
#How do these two figures compare, in terms of water temperature, thermocline depth, etc.?

#Now, let's look plot the temperature of all of the 100 simulations. To do this, run all of the code in the lines below. This is a for-loop, which means that R will go through each of the simulation folders, extract the temperature data, and create a plot.  If you have your plotting R window open, then you can see how the lake gets sequentially hotter over time with each simulation.  
for (n in 0:numberOfIncrements) {
 simn <- paste("Sim",n+1,sep="")
 sim_folder_n <- paste(sim_folder,sep='/','Sims',simn,'Results')
 nc_file_n <- file.path(sim_folder_n, 'output.nc')
 tempoffset <- startValue + n*((endValue-startValue)/numberOfIncrements)
 simlabel <- paste(simn, "temperature offset:", tempoffset)
 print(simlabel)
 plot_temp(file=nc_file_n, fig_path=FALSE)
} 

#At this point, it's now time for you to design your own "experiment" with your partner and use the GRAPLEr to examine the offsets of a meteorological variable and magnitude of your choice. Create some figures from your simulation and share them with the class. 

#Thinking ahead: how could you use the GRAPLEr in your own research? It can run on any GLM model (not just Awesome Lake, but your own research lake!) so think through what science questions you could ask using this R package.

#Bravo, you are done!


