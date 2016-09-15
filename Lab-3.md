### Lab 3 In Class Work

     /*Lab 3*/
     ***Working on categorical variables this week;
	/*Look at frequencies and percentages. No means, because the value itself is unimportant*/
		/*Ordinal variables= ordered. Like "mostly, sometimes, never"*/
		*Nominal variables= No order. "Dogs cats and fish";

     LIBNAME lab3 'S:\course\BIOS500\WEISS\DATASETS';

     *provide variable names under comand "Tables" to generate a frequency table for that variable;
     PROC FREQ data=lab3.exposure;
	tables type_work activity_level;
     RUN;

     *add an asterisk between variables to combine both variables into a single table for cross tabulations;
     *First variable named goes down left side, 2nd variable goes across top;
     *table on the upper left hand side will indicate what the 4 #s in each box correspond to. Frequency, Percentage of TOTAL # of responses, Row percent gives % within that row, and column percent;
     PROC FREQ data=lab3.exposure;
	tables type_work*activity_level;
     RUN;

     /*OPTIONS for tables*/
     **nopercent= without percentages
     norow=doesn't show row percentages
     nocol=doesn't show column percentages
     nofreq=doesn't show frequencies
     nocum=doesn't show cumulative percentages
     list= don't get row or column percentages, presents info as a list rather than standard table output
     missing=counts missing values as separate category, rather than just exclude them;
     PROC FREQ data=lab3.exposure;
     	tables type_work*activity_level / list;
     RUN;

     *this command line will produce an normal cross tab table but without the percentage values;
     PROC FREQ data=lab3.exposure;
     	tables type_work*activity_level / nopercent;
     RUN;

     *On a crosstabulation table, disease on the left and exposure on the top;

     *this command line will produce an normal cross tab table but without the percentage values;
     PROC FREQ data=lab3.exposure;
     	tables sex*type_work*activity_level / nocol nopercent;
     RUN;

     *these next two procedures will do the same thing. sex*var1*var2 = sex*(var1 var2);
     PROC FREQ data=lab3.exposure;
     	tables sex*hx_smoke*marital_status;
     RUN;

     PROC FREQ data=lab3.exposure;
     	tables sex*(hx_smoke marital_status);
     RUN;
     
     *This variable (diabetes) has a few values missing. This procedure indicates this value at the bottom of the table;
     *SAS does not include the 3 missing values in the calculation (as indicated by the fact that the percentages still add to 100);
     PROC FREQ data=lab3.exposure;
     	tables diabetes;
     RUN;

     *This procedure now has the missing people in the calculations, rather than ignoring these people;
     PROC FREQ data=lab3.exposure;
     	tables diabetes / missing;
     RUN;

     *This is review from last week;
     PROC UNIVARIATE data=lab3.exposure;
     	var age;
     	class sex;
     RUN;

     *Use a where statement to pull only certain data; 
     	*Quotes required for characters, and these are case sensitive;
     	*DO NOT USE QUOTES for numbers;
     PROC UNIVARIATE data=lab3.exposure;
     	var age;
     	where sex='M';
     RUN;

     PROC FREQ data=lab3.exposure;
     	table smoke;
     	where chol>190 and sex='M';
     RUN;

     *This will save your working data as a temporary file to mess around with the data;
     *exposure2 is the work library that copies the exposure library;
     DATA work.exposure2;
     	set bios500.exposure;
     RUN;

### Homework

/*Lab 3 homework*/

LIBNAME hw3 'S:\course\BIOS500\WEISS\DATASETS';

*Question 1-3;
*requesting that SAS do the rounding for me;
*median for Q1/ max for Q2/ 3rd quartile for Q3 (this would be the value that only 25% of the sample reported exercising more than...;
PROC MEANS data=hw3.Physical_activity2013 maxdec=0 median max q3;
	var modtot;
RUN;

*Question 4-5;
*max for Q4, nmiss (number of missing fields) for Q5;
PROC MEANS data=hw3.Physical_activity2013 maxdec=0 max nmiss;
	var allexer;
RUN;

*Question 6-7;
*Requesting the median (Q6) and min (Q7) number of minutes of exercise for the people who answered in each category of the "enough exercise" variable;
PROC MEANS data=hw3.Physical_activity2013 maxdec=0 median min;
	var modtot;
	class enough_exercise;
RUN;

*Question 8-9;
*Requesting the mean(Q8) and median (Q9) number of minutes of exercise for the people who meet CDC guidelines (using where statement for this);
PROC MEANS data=hw3.Physical_activity2013 maxdec=0 mean median;
	var modtot;
	where CDC_enough=1;
RUN;

*Q10;
*Run univariate and look at skewness;
PROC UNIVARIATE data=hw3.Physical_activity2013;
	var modtot;
RUN;

*Question 11;
*Requesting the frequency of each response for the "enough exercise" variable;
*not sure if anything is missing, so counting that separately;
PROC FREQ data=hw3.Physical_activity2013;
	tables enough_exercise / missing;
RUN;

*Question 12;
*Requesting the frequency of each response for the "CDC enough" variable;
PROC FREQ data=hw3.Physical_activity2013;
	tables CDC_enough / missing;
RUN;

*Question 13-14;
*Requesting the frequency of each response for the "enough exercise" variable for people who did meet CDC guidelines;
PROC FREQ data=hw3.Physical_activity2013;
	tables enough_exercise*CDC_enough / missing nocol;
RUN;

*Question 15;
*Requesting the frequency of each response for the "enough exercise" variable for people who did not follow CDC guidelines;
PROC FREQ data=hw3.Physical_activity2013;
	tables enough_exercise*CDC_enough / missing;
	where CDC_enough=0;
RUN;

*Question 16;
*Requesting the frequency of each response for the "CDC enough" variable;
PROC FREQ data=hw3.Physical_activity2013;
	tables enough_exercise*CDC_enough / missing nocol norow nofreq;
RUN;

*Question 17;
*Make a plot that shows the relationship between total number of minutes/week of moderate
exercise (modtot) and total number of minutes/week of strenuous exercise (strentot). Distinguish
between those following the CDC guidelines (“compliers”, CDC_enough=1) and those not following
the guidelines (non-compliers, (CDC_enough=0);


*Question 18;
*Make a plot that show the distribution of total minutes/week of moderate and strenuous exercise
(allexer) by “I get enough exercise” categories (enough_exercise);