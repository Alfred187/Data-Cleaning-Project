# Data-Cleaning-Project using SQL
## Project Overview
This project used the World Layoffs dataset, which contains information on global layoffs that occurred between 2020 and 2023 during and after the COVID-19 pandemic. The dataset includes details such as the total number of employees laid off, percentage of the workforce laid off, total funds raised by each company, and the company's funding stage.

Before conducting any analysis, I performed a comprehensive data cleaning process to improve the quality and reliability of the dataset. I began by investigating missing values and blank entries in key columns to determine the most appropriate treatment. Next, I identified and removed duplicate records to ensure data integrity. I then standardized the data by correcting inconsistencies in text values, formatting, and date fields, creating a uniform structure across the dataset. Finally, I removed unnecessary columns that were not relevant to the analysis, resulting in a clean, consistent, and analysis-ready dataset.

## Project Objectives
1. Assess the quality of the dataset by identifying missing values, blank fields, duplicate records, and inconsistencies.
2. Clean and preprocess the data to improve its accuracy, completeness, and reliability for analysis.
3. Remove duplicate records to ensure each observation is unique and prevent misleading analytical results.
4. Handle missing values by investigating null and blank entries and applying appropriate cleaning techniques.
5. Standardize the dataset by ensuring consistency in company names, industry names, country names, dates, and other categorical variables.
6. Remove unnecessary columns that do not contribute to the analysis, resulting in a streamlined dataset.
7. Prepare an analysis-ready dataset that can be used to explore trends in global layoffs between 2020 and 2023.
8. Demonstrate practical SQL data cleaning techniques, including data validation, duplicate removal, handling missing values, and data standardization.

## SQL code
### Removing Duplicates
``` sql
with duplicate_cte as
(
select *,
row_number() over(
partition by company, location, total_laid_off, percentage_laid_off, `date`,
stage, country, funds_raised_millions) as row_num
from layoffs_staging
)
select *
from duplicate_cte
where row_num > 1;

select *
from layoffs_staging
where company = 'Casper';

with duplicate_cte as
(
select *,
row_number() over(
partition by company, location, total_laid_off, percentage_laid_off, `date`,
stage, country, funds_raised_millions) as row_num
from layoffs_staging
)
delete
from duplicate_cte
where row_num > 1;


CREATE TABLE `layoffs_staging2` (
  `company` text,
  `location` text,
  `industry` text,
  `total_laid_off` int DEFAULT NULL,
  `percentage_laid_off` text,
  `date` text,
  `stage` text,
  `country` text,
  `funds_raised_millions` int DEFAULT NULL,
  `row_num` int
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

select *
from layoffs_staging2
where row_num > 1;

insert into layoffs_staging2
select *,
row_number() over(
partition by company, location, total_laid_off, percentage_laid_off, `date`,
stage, country, funds_raised_millions) as row_num
from layoffs_staging;

delete
from layoffs_staging2
where row_num > 1;
```
### Standardizing Data
``` sql
select company, trim(company)
from layoffs_staging2;

update layoffs_staging2
set company = trim(company);

select *
from layoffs_staging2
where industry like 'crypto%';

update layoffs_staging2
set industry = 'Crypto'
where industry like 'Crypto%';

select distinct industry
from layoffs_staging2;

select distinct country, trim(trailing '.' from country)
from layoffs_staging2
order by 1;

update layoffs_staging2
set country = trim(trailing '.' from country)
where country like 'United States%';

select `date`,
str_to_date(`date`, '%m/%d/%Y')
from layoffs_staging2;

update layoffs_staging2
set `date` = str_to_date(`date`, '%m/%d/%Y');

alter table layoffs_staging2
modify column `date` date;
```
### Removing Null Values or Blanks
```sql
select *
from layoffs_staging2
where total_laid_off is null
and percentage_laid_off is null;

select*
from layoffs_staging2
where industry is null
or industry = '';

select *
from layoffs_staging2 t1
join layoffs_staging2 t2
	on t1.company = t2.company
    and t1.location = t2.location
where (t1.industry is null or t1.industry = '')
and t2.industry is not null;

update layoffs_staging2
set industry = null
where industry = '';

update layoffs_staging2 t1
join layoffs_staging2 t2
	on t1.company = t2.company
    and t1.location = t2.location
set t1.industry = t2.industry
where t1.industry is null 
and t2.industry is not null;

select *
from layoffs_staging2
where company = 'Airbnb';


delete
from layoffs_staging2
where total_laid_off is null
and percentage_laid_off is null;
```
### Removing the unwanted column
```sql
alter table layoffs_staging2
drop column row_num;

select *
from layoffs_staging2;
```

select *
from layoffs_staging2
where row_num > 1;
