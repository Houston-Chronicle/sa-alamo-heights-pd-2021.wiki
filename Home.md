# Terms to Know

offense — a "charge" except it shouldn't be known as a charge since some of these aren't high profile

incident — the event surrounding the offenses, an incident could have multiple offenses associated with it

# Variables to Know

## data-processing-cleaning.Rmd

**raw_20(yearnumber)** = the data I received from Alamo Heights PD for that specific year

**clean_20(yearnumber)** = the clean version of the data for that specific year. In this version, I
* put the correct information in the correct columns
* made sure each offense was associated with the correct incident
* separated out each offense (to the best of my ability)
* associated each offense with an incident in a single line so charges could be seen easily

**incidents** = the clean data binded together

## alamo-official-code.Rmd

**nibrs** = file with the FBI standard codes

**alamo_codes_priority** = file with the AHPD standard codes

**clean_nibrs** = raw data is a tabula-scraped version of the data, so this organizes it, ensures that the offense description is on one line

**alamo_codes** = clean_nibrs and alamo_codes_priority joined together

## offense-cleaning.Rmd

**incidents_clean** = the incidents file from data-processing-cleaning cleaned up so incidents will eventually join together with the alamo_codes 

**incidents_longer** = the first attempt at separating each offense from the incident
* value is the offense, listed by itself (hopefully)
* word_cnt is a column used to literally count the words in a value
* value_clean is how I do any fixing of specific offenses when the number of words in the offense moves on to two lines — and then some altering to ensure that it doesn't pick up many other phrases that should be standalone charges

**clean_offenses** = the final clean version of all the charges properly separated

I then look at the incidents that were joined together or failed to join together

## analyis-alamo-pd.Rmd

**codes_classified** = file, approved by chief of police, where we define priorities of offenses and evaluate whether an offense is a property crime

**clean_codes_classified** = ignoring the classes, codes, types, etc. associated with a specific offense to only look at the priority and property_crime columns -- an offense can have different codes associated with it depending on the situation, but we just care about the priority and property crime for our evaluation -- which is the same throughout (as checked in values_doubled_check)

**full_offenses_pd_approved** = the dataset with every offense recorded by AHPD since 2011, the incident number, date, officer, address, etc, AND information about the property crime evaluation and priority of the offense

**year_count** = looking at increases and decreases in specific offenses over time, filtered it so there has to be an increase/decrease of about 15 crimes between 2020 and 2021. 

So, I did some analysis by offenses in terms of priority and property crime, but the real magic is looking at the incident. SO

**prep_by_incident** = specifically looking at each incident and their priority, I create a table that has the incident and the count of different priorities associated with them

**incident_real_priority** == this is where I over-rule priorities. I say, if an incident has a very high priority offense with it, make it a very high priority. Same with high and medium offenses. 

I do a bit of guessing and checking to make sure it worked out well

**final_chief_approved_by_incident** == I look at the most basic information about an incident (the number, list of offenses, date, year, and tru_priority) and join it to the incident_real_priority sheet

**priority_year_grouping_incident** == a tally of the priorities and how they've changed throughout the years

**prep_by_incident_prop** == specifically looking at each incident and the property crime evaluation associated with the offenses

**incident_real_property** == making sure that when there are both property crimes and non-property crimes in an incident, we designate that incident as a property crime

**final_chief_approved_by_incident_prop** == I look at the most basic information about an incident (the number, list of offenses, date, year, and tru_priority) and join it to the incident_real_property sheet

**incident_property_crime_grouping** == a tally of property crimes and how they've changed throughout the years
