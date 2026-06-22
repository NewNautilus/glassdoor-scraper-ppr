[Glassdoor Scraper Ppr](https://apify.com/memo23/glassdoor-scraper-ppr?fpr=data)

Access our Glassdoor.com Scraper with pay-per-result pricing, or explore our subscription version [here](https://apify.com/memo23/apify-glassdoor-reviews-scraper).

## How it works

Extract detailed employee reviews, interviews, office locations, salary estimates, job postings, company details, and individual job ads from Glassdoor. Gather comprehensive insights including ratings, comments, interview questions, company responses, office locations, salary data, job details, and company information such as size, industry, ratings, and employee counts. This actor allows you to scrape:

- Reviews
- Interviews
- Office locations
- Salaries
- Jobs
- Individual job ads
- Company details/overview
- Culture/Diversity data
- Benefits data
- Optionally include all reviews or all salaries from all available languages (eng, fra, por, spa, ita, nld, deu) by enabling the respective input flags.

Get important details such as review title, description, rating, date, location, author's job title, interview questions, interview details, office locations, salary statistics, job postings, and comprehensive company information including industry classification, size, ratings, and various metrics.

## Features

- **Company-Specific Scraping**: Target any Glassdoor company page to extract all associated reviews, interviews, office locations, salary estimates, job postings, company details, culture/diversity data, and benefits data.
- **Individual Job Ad Scraping**: Extract detailed information from specific job listings by providing the job listing URL.
- **Comprehensive Data Collection**:

- Review data: ratings, titles, pros, cons, and company responses
- Interview data: questions, details, and experience
- Location data: office addresses and geographical information
- Salary data: detailed salary statistics and compensation breakdowns
- Job data: current openings, requirements, and compensation details
- Individual job ad data: detailed job description, requirements, benefits, and company information
- Company data: industry classification, size, ratings, employee counts, and corporate information
- Culture/Diversity data: demographic ratings grouped by categories such as gender, race/ethnicity, sexual orientation, etc.
- Benefits data: aggregated benefit statistics and employee feedback
- Multi-language Data Inclusion: Optionally include all reviews or all salaries from all supported languages, not just the default language, by enabling includeAllReviews or includeAllSalaries.
- **Salary Filtering Support**: Scrape salary data based on filters applied in the URL. For example:

- Filter by job function: `https://www.glassdoor.com/Salary/WalkMe-Salaries-E699721.htm?jobFunction=1007&jobTitleLabel=&jobTitleId=&locationName=&locationId=&locationType=&sort.sortType=&baseOrTotal=&payPeriod= `
- Filter by location: `https://www.glassdoor.com/Salary/WalkMe-Salaries-E699721.htm?locationName=San+Francisco`
- Filter by pay period: `https://www.glassdoor.com/Salary/WalkMe-Salaries-E699721.htm?payPeriod=HOURLY`
- **Filter by job title** (auto-extracted from the `_KO<start>,<end>` slug Glassdoor itself uses, or via `?jobTitleText=...`): `https://www.glassdoor.co.in/Salary/Tucows-Customer-Service-Representative-Canada-Salaries-EJI_IE6018.0,6_KO7,38_IL.39,45_IN3.htm` → restricts the run to "Customer Service Representative" salaries.
- **Filter by experience level** via `?experienceLevel=<bucket>` — accepted buckets match Glassdoor's `YearsOfExperienceEnum`: `LESS_THAN_ONE`, `ONE_TO_THREE`, `FOUR_TO_SIX`, `SEVEN_TO_NINE`, `TEN_TO_FOURTEEN`, `FIFTEEN_PLUS`. Example: `…Salaries-EJI_IE6018.0,6_KO7,38_IL.39,45_IN3.htm?experienceLevel=ONE_TO_THREE`.
This ensures that only the filtered salary data is retrieved.
- **Detailed Per-Title Salary Breakdown**: When a salary URL specifies a job title (via the `_KO` slug or `jobTitleText`), the actor automatically issues a second mobile-graph request (`SalaryDetails_iOS`) and pushes an extra dataset item containing **individual salary records, related job titles, demographic breakdowns, and the list of countries where data is available** — alongside the standard aggregated estimates. Adding `experienceLevel` to the URL filters that breakdown to the chosen experience bucket. See the *Detailed Salary Data Structure* section below for the shape.
- **Automatic Location Name Resolution** *(reviews & salaries)*: You can pass a Glassdoor URL with just a human-readable location name and skip the cryptic ID/type parameters — the scraper resolves them for you so the filter actually applies. Both URL conventions Glassdoor uses are supported:

- Reviews: `https://www.glassdoor.com/Reviews/BAT-Reviews-E8378.htm?filter.location=Bangladesh` → auto-enriched to `&filter.locationId=27&filter.locationType=N` and returns the **187** Bangladesh reviews. (If you submit the bare URL on glassdoor.com itself, the page silently falls back to ~3,960 *worldwide* English reviews — this scraper routes around that bug.)
- Salaries: `https://www.glassdoor.com/Salary/Apple-Salaries-E1138.htm?locationName=London` → auto-enriched with the matching `locationId` and `locationType`.
- You can still pass full IDs explicitly (e.g. `?filter.locationId=27&filter.locationType=N`) — the resolver is a no-op when the IDs are already present.
- Resolution is best-effort: if Glassdoor's autocomplete can't match the name (e.g. ambiguous or misspelled), the scraper logs a warning and continues with worldwide results rather than failing the run.
- **Self-Healing Mobile-Graph Authentication**: All mobile-graph requests (reviews, salaries, interviews, benefits, etc.) carry a `x-gd-auth-token` JWT, which Glassdoor rotates aggressively. The actor ships with an embedded "remember me" JWT valid through **September 2027** and additionally:

- **Proactively refreshes** the token once at startup by pinging Glassdoor's `/fb-auth/users/link` endpoint — the very first scraping request rides on a freshly minted JWT.
- **Passively refreshes** the in-memory token on every successful response that returns an `x-gd-auth-token-refreshed` header, so long runs keep using the latest valid token.
- **Override hatch**: set the `GLASSDOOR_X_GD_AUTH_TOKEN` environment variable on your Apify actor (or your shell, when running locally) to inject a JWT you captured manually. Useful only if the embedded default is ever revoked early — you should never need to touch this in normal operation.
- **Customizable Scraping**: Set the maximum number of reviews, interviews, locations, salaries, jobs, culture/diversity data, or benefits to scrape **per input URL** based on your needs.
- **Free User Limits**: Free or non-paying users can be limited to a smaller number of output data items depending on account permissions and run charging limits. Paid users can scrape more data by increasing the allowed run budget and `maxItems`.
- **Multi-language Support**: Capable of scraping content in various languages (as shown in the French example).
- **Proxy Support**: Utilize proxy configurations to enhance scraping reliability and avoid rate limiting.

## How to Use

1. **Set Up**: Ensure you have an Apify account and access to the Glassdoor scraper actor.
2. **Configure Input**:

- **Start URLs**:

- For company pages: Enter the Glassdoor company URL (e.g., `https://www.glassdoor.fr/Avis/Company-Name-Avis-E123456.htm`).
- For individual job ads: Enter the specific job listing URL (e.g., `https://www.glassdoor.com/job-listing/business-development-executive-karachi-acca-JV_IC3212296_KO0,38_KE39,43.htm?jl=1009741140507`).
- **Command**: Choose what to scrape:

- "reviews" for company reviews
- "interviews" for interview experiences
- "locations" for office locations
- "salaries" for salary data
- "jobs" for job postings (automatically detects if URL is a job listing)
- "overview" for company details/information
- "cultureDiversity" for culture/diversity data
- "benefits" for benefits data
- `includeAllReviews`: `boolean` – Include all possible reviews in the output from all available languages like: `'eng', 'fra', 'por', 'spa', 'ita', 'nld', 'deu'`. Default: `false`.
- `includeAllSalaries`: `boolean` – Include all possible salaries in the output from all available languages like: `'eng', 'fra', 'por', 'spa', 'ita', 'nld', 'deu'`. Default: `false`.
- **Date Filtering** (Optional):

- `reviewsStartDate`: Filter reviews newer than this date (YYYY-MM-DD).
- `interviewsStartDate`: Filter interviews newer than this date (YYYY-MM-DD).
- `benefitsStartDate`: Filter benefits newer than this date (YYYY-MM-DD).
- **Max number of items per URL**: Set the maximum number of items to scrape **FROM EACH input URL** (optional, default: `100`). If you provide 3 URLs and set this to 100, you can get up to 300 total items (100 from each URL).
- **Cookies**: Add any necessary cookies for authentication.
- **Proxy Configuration**: Set up proxy settings for enhanced reliability (recommended).
3. **Run the Scraper**: Launch the actor on the Apify platform.
4. **Collect Data**: Retrieve the scraped data in your preferred format (JSON, CSV, etc.).

### Scraping Individual Job Ads

To scrape a specific job listing, simply provide the job listing URL as the Start URL. The scraper will automatically detect that it's a job listing and extract detailed information including:

- Job title and description
- Company information
- Location details
- Salary information (if available)
- Job requirements and responsibilities
- Application details
- Benefits and perks
- Company ratings and reviews summary

Example job listing URL format:

```
https://www.glassdoor.com/job-listing/job-title-company-name-JV_IC1234567_KO0,10_KE11,20.htm?jl=123456789012
```

For job listings, you don't need to specify the command as it will be automatically detected.

## Input Parameters

- `startUrls`: Array of Glassdoor company URLs to scrape.
- `command`: Choose what to scrape (either "reviews", "interviews", "locations", "salaries", "jobs", "overview", "cultureDiversity", or "benefits").
- `includes`: Include only reviews containing specific keywords.
- `includeCompanyReviewStats`: Include Company Review Stats.
- `includeCompanyInterviewStats`: Include Company Interview Stats.
- `maxItems`: Maximum number of items to scrape **per input URL** (default: 100). Each URL will be processed independently up to this limit.
- Free or non-paying users may still be capped to a smaller number of output data items than requested, based on actor charging limits and account permissions.
- `maxConcurrency`: Maximum number of pages that can be processed at the same time (default: 10).
- `minConcurrency`: Minimum number of pages that will be processed at the same time (default: 1).
- `maxRequestRetries`: Number of times the crawler will retry a failed request before giving up (default: 3).
- `reviewsStartDate`: Filter reviews newer than this date (YYYY-MM-DD).
- `interviewsStartDate`: Filter interviews newer than this date (YYYY-MM-DD).
- `benefitsStartDate`: Filter benefits newer than this date (YYYY-MM-DD).
- `proxy`: Proxy settings for the scraper (recommended).

## Output Structure

The scraper provides detailed information for each review, interview, location, or salary. Here's a sample of the review data structure:

### Review Data Structure

```
{
    "__typename": "EmployerReviewRG",
    "advice": null,
    "adviceOriginal": null,
    "cons": "No much competition, which means being laid back most of the time",
    "consOriginal": null,
    "countHelpful": 0,
    "countNotHelpful": 0,
    "employer": {
      "__typename": "Employer",
      "id": 10052,
      "largeLogoUrl": "https://media.glassdoor.com/sqll/10052/reliance-industries-squarelogo.png",
      "regularLogoUrl": "https://media.glassdoor.com/sql/10052/reliance-industries-squarelogo.png",
      "shortName": "Reliance Industries"
    },
    "employerResponses": [],
    "employmentStatus": "REGULAR",
    "featured": false,
    "flaggingDisabled": null,
    "isCurrentJob": true,
    "jobTitle": {
      "__typename": "JobTitle",
      "id": 1185487,
      "text": "Private Sector Specialist"
    },
    "languageId": "eng",
    "lengthOfEmployment": 1,
    "location": {
      "__typename": "City",
      "id": 1138213,
      "name": "Washington, DC",
      "type": "CITY"
    },
    "originalLanguageId": null,
    "pros": "Friendly environment, good salary scale",
    "prosOriginal": null,
    "ratingBusinessOutlook": "POSITIVE",
    "ratingCareerOpportunities": 5,
    "ratingCeo": "APPROVE",
    "ratingCompensationAndBenefits": 5,
    "ratingCultureAndValues": 5,
    "ratingDiversityAndInclusion": 5,
    "ratingOverall": 5,
    "ratingRecommendToFriend": "POSITIVE",
    "ratingSeniorLeadership": 5,
    "ratingWorkLifeBalance": 5,
    "reviewDateTime": "2023-12-17T11:56:29.123",
    "reviewId": 82665673,
    "summary": "Amazing",
    "summaryOriginal": null,
    "translationMethod": null,
    "companyReviewStats": {
        "demographicRatingsRG": [
            {
                "__typename": "DemographicRatings",
                "category": "gender",
                "categoryRatings": [
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "man",
                        "ratings": null
                    },
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "woman",
                        "ratings": {
                            "__typename": "EmployerRatings",
                            "businessOutlookRating": 0.17,
                            "careerOpportunitiesRating": 2.9,
                            "ceoRating": -1,
                            "compensationAndBenefitsRating": 2.3,
                            "cultureAndValuesRating": 3.7,
                            "diversityAndInclusionRating": 3.9,
                            "overallRating": 3.6,
                            "recommendToFriendRating": 0.8,
                            "reviewCount": 10
                        }
                    },
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "nonBinary",
                        "ratings": null
                    }
                ]
            },
            {
                "__typename": "DemographicRatings",
                "category": "raceEthnicity",
                "categoryRatings": [
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "white",
                        "ratings": {
                            "__typename": "EmployerRatings",
                            "businessOutlookRating": 0.17,
                            "careerOpportunitiesRating": 2.9,
                            "ceoRating": -1,
                            "compensationAndBenefitsRating": 2.3,
                            "cultureAndValuesRating": 3.7,
                            "diversityAndInclusionRating": 3.9,
                            "overallRating": 3.6,
                            "recommendToFriendRating": 0.79,
                            "reviewCount": 11
                        }
                    }
                ]
            },
            {
                "__typename": "DemographicRatings",
                "category": "sexualOrientation",
                "categoryRatings": [
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "yes",
                        "ratings": null
                    },
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "no",
                        "ratings": {
                            "__typename": "EmployerRatings",
                            "businessOutlookRating": 0,
                            "careerOpportunitiesRating": 2.4,
                            "ceoRating": -1,
                            "compensationAndBenefitsRating": 2.4,
                            "cultureAndValuesRating": 4.1,
                            "diversityAndInclusionRating": 4.3,
                            "overallRating": 3.4,
                            "recommendToFriendRating": 0.75,
                            "reviewCount": 6
                        }
                    }
                ]
            },
            {
                "__typename": "DemographicRatings",
                "category": "disability",
                "categoryRatings": [
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "yes",
                        "ratings": null
                    },
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "no",
                        "ratings": {
                            "__typename": "EmployerRatings",
                            "businessOutlookRating": 0.11,
                            "careerOpportunitiesRating": 2.8,
                            "ceoRating": -1,
                            "compensationAndBenefitsRating": 2,
                            "cultureAndValuesRating": 3.6,
                            "diversityAndInclusionRating": 3.7,
                            "overallRating": 3.4,
                            "recommendToFriendRating": 0.77,
                            "reviewCount": 9
                        }
                    }
                ]
            },
            {
                "__typename": "DemographicRatings",
                "category": "parentOrCaregiver",
                "categoryRatings": [
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "parentOrGuardian",
                        "ratings": null
                    },
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "caregiver",
                        "ratings": null
                    },
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "no",
                        "ratings": {
                            "__typename": "EmployerRatings",
                            "businessOutlookRating": 0.5,
                            "careerOpportunitiesRating": 3.3,
                            "ceoRating": -1,
                            "compensationAndBenefitsRating": 2.4,
                            "cultureAndValuesRating": 3.3,
                            "diversityAndInclusionRating": 3.3,
                            "overallRating": 3.5,
                            "recommendToFriendRating": 0.96,
                            "reviewCount": 7
                        }
                    }
                ]
            },
            {
                "__typename": "DemographicRatings",
                "category": "veteranStatus",
                "categoryRatings": [
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "yes",
                        "ratings": null
                    },
                    {
                        "__typename": "DemographicCategoryValueRatings",
                        "categoryValue": "no",
                        "ratings": {
                            "__typename": "EmployerRatings",
                            "businessOutlookRating": 0.13,
                            "careerOpportunitiesRating": 2.6,
                            "ceoRating": -1,
                            "compensationAndBenefitsRating": 2.5,
                            "cultureAndValuesRating": 3.8,
                            "diversityAndInclusionRating": 3.9,
                            "overallRating": 3.2,
                            "recommendToFriendRating": 0.58,
                            "reviewCount": 11
                        }
                    }
                ]
            }
        ],
        "employerReviewsRG": {
            "__typename": "EmployerReviewsRG",
            "allReviewsCount": 47,
            "currentPage": 0,
            "filteredReviewsCount": 45,
            "filteredReviewsCountByLang": [
                {
                    "__typename": "ReviewsCountByLanguage",
                    "count": 45,
                    "isoLanguage": "eng"
                }
            ],
            "numberOfPages": 1,
            "queryJobTitle": null,
            "ratingCountDistribution": {
                "__typename": "RatingCountDistribution",
                "overall": {
                    "_1": 5,
                    "_2": 5,
                    "_3": 6,
                    "_4": 12,
                    "_5": 17,
                    "__typename": "FiveStarRatingCountDistribution"
                }
            },
            "ratings": {
                "__typename": "EmployerRatings",
                "careerOpportunitiesRating": 3.4,
                "ceoRating": 1,
                "compensationAndBenefitsRating": 3.1,
                "cultureAndValuesRating": 4.3,
                "diversityAndInclusionRating": 4.2,
                "overallRating": 3.9,
                "ratedCeo": {
                    "__typename": "Ceo",
                    "name": "Rachelle Rutherford",
                    "photoUrl": "https://media.glassdoor.com/people/sql/839181/kids-on-the-move-ceo1707094358919.png",
                    "title": "Chief Executive Officer"
                },
                "recommendToFriendRating": 0.82,
                "seniorManagementRating": 3.9,
                "workLifeBalanceRating": 3.9
            },
            "reviews": [
                {
                    "__typename": "EmployerReviewRG",
                    "advice": null,
                    "cons": "not a ton of downsides",
                    "countHelpful": 0,
                    "employer": {
                        "__typename": "Employer",
                        "id": 839181,
                        "name": "Kids on the Move",
                        "squareLogoUrl": "https://media.glassdoor.com/sql/839181/kids-on-the-move-squarelogo-1499250691084.png"
                    },
                    "employerResponses": [],
                    "featured": false,
                    "hasEmployerResponse": false,
                    "isCurrentJob": true,
                    "jobTitle": {
                        "__typename": "JobTitle",
                        "text": "VP of Grant Strategy and Operations"
                    },
                    "lengthOfEmployment": 9,
                    "location": {
                        "__typename": "City",
                        "id": 1128244,
                        "name": "Orem, UT",
                        "type": "CITY"
                    },
                    "pros": "Most employees working for Kids on the Move are here because they love what they do. \nThe culture is amazing, they really do care about their employees.\nmaking huge strides to fill the service gaps for families in the community.\ndedicated executive team.",
                    "ratingBusinessOutlook": "POSITIVE",
                    "ratingCareerOpportunities": 5,
                    "ratingCeo": "APPROVE",
                    "ratingCompensationAndBenefits": 5,
                    "ratingCultureAndValues": 5,
                    "ratingDiversityAndInclusion": 5,
                    "ratingOverall": 5,
                    "ratingRecommendToFriend": "POSITIVE",
                    "ratingSeniorLeadership": 5,
                    "ratingWorkLifeBalance": 5,
                    "reviewDateTime": "2024-12-13T15:00:29.823",
                    "reviewId": 93656313,
                    "summary": "Great culture very rewarding"
                }
            ],
            "sortCriteria": {
                "__typename": "SortCriteria2",
                "isAscending": false,
                "sortType": "RELEVANCE"
            }
        }
    }
}
```

### Review Field Descriptions:

- `__typename`: Type of the object (indicates it's an employer review).
- `advice`: Advice given to the company by the reviewer (if any).
- `adviceOriginal`: Original version of the advice if translation is used.
- `cons`: Negative aspects mentioned by the reviewer.
- `consOriginal`: Original version of the cons if translation is used.
- `countHelpful`: Number of users who found the review helpful.
- `countNotHelpful`: Number of users who found the review not helpful.
- `employer`: Information about the employer.

- `id`: Unique identifier for the employer.
- `largeLogoUrl`: URL to the large version of the employer's logo.
- `regularLogoUrl`: URL to the regular version of the employer's logo.
- `shortName`: Short name of the employer.
- `employerResponses`: Company's responses to the review (if any).
- `employmentStatus`: Employment status of the reviewer (e.g., "REGULAR").
- `featured`: Indicates if the review is featured.
- `flaggingDisabled`: Indicates if flagging the review is disabled.
- `isCurrentJob`: Boolean indicating if the reviewer is a current employee.
- `jobTitle`: Information about the reviewer's job title.

- `id`: Unique identifier for the job title.
- `text`: The job title text.
- `languageId`: Language identifier of the review.
- `lengthOfEmployment`: Duration of employment in years.
- `location`: Location of the reviewer.

- `id`: Unique identifier for the location.
- `name`: Name of the location.
- `type`: Type of location (e.g., "CITY").
- `originalLanguageId`: Original language of the review if translation is used.
- `pros`: Positive aspects mentioned by the reviewer.
- `prosOriginal`: Original version of the pros if translation is used.
- `ratingBusinessOutlook`: Business outlook rating (e.g., "POSITIVE").
- `ratingCareerOpportunities`: Rating for career opportunities (1-5 scale).
- `ratingCeo`: CEO approval rating (e.g., "APPROVE").
- `ratingCompensationAndBenefits`: Rating for compensation and benefits (1-5 scale).
- `ratingCultureAndValues`: Rating for culture and values (1-5 scale).
- `ratingDiversityAndInclusion`: Rating for diversity and inclusion (1-5 scale).
- `ratingOverall`: Overall rating of the company (1-5 scale).
- `ratingRecommendToFriend`: Whether the reviewer would recommend the company to a friend (e.g., "POSITIVE").
- `ratingSeniorLeadership`: Rating for senior leadership (1-5 scale).
- `ratingWorkLifeBalance`: Rating for work-life balance (1-5 scale).
- `reviewDateTime`: Date and time when the review was posted.
- `reviewId`: Unique identifier for the review.
- `summary`: Summary or title of the review.
- `summaryOriginal`: Original version of the summary if translation is used.
- `translationMethod`: Method of translation used (if applicable).

#### `companyReviewStats` Field Descriptions:

- `demographicRatingsRG`: Array of demographic ratings grouped by categories such as gender, race/ethnicity, sexual orientation, disability, etc.

- `category`: The demographic category (e.g., "gender", "raceEthnicity").
- `categoryRatings`: Array of ratings for specific demographic values within the category.

- `categoryValue`: The specific demographic value (e.g., "man", "woman").
- `ratings`: Ratings for the demographic value, including:

- `businessOutlookRating`: Rating for business outlook (0-5 scale).
- `careerOpportunitiesRating`: Rating for career opportunities (0-5 scale).
- `ceoRating`: CEO approval rating (0-5 scale).
- `compensationAndBenefitsRating`: Rating for compensation and benefits (0-5 scale).
- `cultureAndValuesRating`: Rating for culture and values (0-5 scale).
- `diversityAndInclusionRating`: Rating for diversity and inclusion (0-5 scale).
- `overallRating`: Overall rating for the demographic value (0-5 scale).
- `recommendToFriendRating`: Percentage of respondents recommending the company to a friend (0-1 scale).
- `reviewCount`: Number of reviews for the demographic value.
- `employerReviewsRG`: Object containing aggregated review statistics for the employer.

- `allReviewsCount`: Total number of reviews for the employer.
- `currentPage`: Current page of reviews being displayed.
- `filteredReviewsCount`: Number of reviews after applying filters.
- `filteredReviewsCountByLang`: Array of review counts grouped by language.

- `count`: Number of reviews in the specific language.
- `isoLanguage`: ISO code of the language (e.g., "eng").
- `numberOfPages`: Total number of pages of reviews.
- `queryJobTitle`: Job title used to filter reviews (if applicable).
- `ratingCountDistribution`: Distribution of overall ratings (1-5 stars).

- `_1`, `_2`, `_3`, `_4`, `_5`: Count of reviews for each star rating.
- `ratings`: Aggregated ratings for the employer, including:

- `careerOpportunitiesRating`: Rating for career opportunities (0-5 scale).
- `ceoRating`: CEO approval rating (0-5 scale).
- `compensationAndBenefitsRating`: Rating for compensation and benefits (0-5 scale).
- `cultureAndValuesRating`: Rating for culture and values (0-5 scale).
- `diversityAndInclusionRating`: Rating for diversity and inclusion (0-5 scale).
- `overallRating`: Overall rating for the employer (0-5 scale).
- `recommendToFriendRating`: Percentage of respondents recommending the company to a friend (0-1 scale).
- `seniorManagementRating`: Rating for senior management (0-5 scale).
- `workLifeBalanceRating`: Rating for work-life balance (0-5 scale).
- `ratedCeo`: Information about the CEO.

- `name`: Name of the CEO.
- `photoUrl`: URL to the CEO's photo.
- `title`: Title of the CEO.
- `reviews`: Array of individual reviews for the employer.

- Each review contains fields such as `summary`, `pros`, `cons`, `ratingOverall`, etc.
- `sortCriteria`: Sorting criteria for the reviews.

- `isAscending`: Boolean indicating if the sorting is in ascending order.
- `sortType`: Type of sorting applied (e.g., "RELEVANCE").

### Interview Data Structure

Here's a sample of the interview data structure:

```
{
    "__typename": "InterviewIG",
    "id": 92624279,
    "advice": null,
    "countHelpful": 0,
    "countNotHelpful": 0,
    "currentJobFlag": true,
    "declinedReason": null,
    "difficulty": "AVERAGE",
    "durationDays": null,
    "employerResponses": [],
    "experience": "POSITIVE",
    "featured": false,
    "interviewDateTime": null,
    "jobTitle": {
      "__typename": "JobTitle",
      "text": "Software Engineer"
    },
    "location": {
      "__typename": "Country",
      "type": "COUNTRY",
      "name": "Kuwait"
    },
    "negotiationDescription": null,
    "otherSource": null,
    "otherSteps": null,
    "outcome": "NO_OFFER",
    "processDescription": "Two round of technical interview. Asked basic technical questions on first round and application level questions on second round. There were coding questions which we have to show output. Second round was more about analytical questions.",
    "reviewDateTime": "2024-11-07T09:06:33.793",
    "source": null,
    "userQuestions": [
      {
        "__typename": "InterviewUserQuestionIG",
        "answerCount": 0,
        "id": 7753896,
        "question": "Basic technical questions and coding questions "
      }
    ],
    "companyInterviewStats": {
        "employerInterviews": {
            "__typename": "EmployerInterviewsIG",
            "difficultySubmissionCount": 4,
            "difficultySum": 10,
            "interviewExperienceCounts": [
                {
                    "__typename": "InterviewExperienceCount",
                    "count": 3,
                    "percentage": 75,
                    "type": "POSITIVE"
                },
                {
                    "__typename": "InterviewExperienceCount",
                    "count": 1,
                    "percentage": 25,
                    "type": "NEGATIVE"
                }
            ],
            "interviewObtainedChannelCounts": [
                {
                    "__typename": "InterviewObtainedChannelCount",
                    "count": 1,
                    "percentage": 100,
                    "type": "APPLIED_ONLINE"
                }
            ],
            "totalInterviewCount": 4
        }
    }
}
```

### Interview Field Descriptions:

- `__typename`: Type of the object (indicates it's an interview).
- `id`: Unique identifier for the interview.
- `advice`: Advice given to the company by the interviewee (if any).
- `countHelpful`: Number of users who found the interview review helpful.
- `countNotHelpful`: Number of users who found the interview review not helpful.
- `currentJobFlag`: Boolean indicating if the interviewee is a current employee.
- `declinedReason`: Reason for declining the offer (if applicable).
- `difficulty`: Difficulty level of the interview (e.g., "AVERAGE").
- `durationDays`: Duration of the interview process in days (if applicable).
- `employerResponses`: Company's responses to the interview review (if any).
- `experience`: Overall experience of the interview (e.g., "POSITIVE").
- `featured`: Indicates if the interview review is featured.
- `interviewDateTime`: Date and time when the interview took place.
- `jobTitle`: Information about the job title for which the interview was conducted.

- `text`: The job title text.
- `location`: Location of the interview.

- `type`: Type of location (e.g., "COUNTRY").
- `name`: Name of the location.
- `negotiationDescription`: Description of any negotiation that took place (if applicable).
- `otherSource`: Other sources of information for the interview (if applicable).
- `otherSteps`: Other steps involved in the interview process (if applicable).
- `outcome`: Outcome of the interview (e.g., "NO_OFFER").
- `processDescription`: Description of the interview process, including rounds and types of questions asked.
- `reviewDateTime`: Date and time when the interview review was posted.
- `source`: Source of the interview information (if applicable).
- `userQuestions`: Questions asked during the interview.

- `answerCount`: Number of answers provided for the question.
- `question`: The interview question text.

#### `companyInterviewStats` Field Descriptions:

- `employerInterviews`: Object containing aggregated interview statistics for the employer.

- `difficultySubmissionCount`: Total number of difficulty ratings submitted by interviewees.
- `difficultySum`: Sum of all difficulty ratings submitted (used to calculate average difficulty).
- `interviewExperienceCounts`: Array of counts for different types of interview experiences.

- `count`: Number of interviewees who reported this type of experience.
- `percentage`: Percentage of interviewees who reported this type of experience.
- `type`: Type of experience (e.g., "POSITIVE", "NEGATIVE", "NEUTRAL").
- `interviewObtainedChannelCounts`: Array of counts for different channels through which interviews were obtained.

- `count`: Number of interviewees who reported obtaining the interview through this channel.
- `percentage`: Percentage of interviewees who reported obtaining the interview through this channel.
- `type`: Type of channel (e.g., "APPLIED_ONLINE", "RECRUITER", "EMPLOYEE_REFERRAL").
- `totalInterviewCount`: Total number of interviews reported for the employer.

### Location Data Structure

Here's a sample of the location data structure:

```
{
    "__typename": "EmployerOfficeAddressEG",
    "addressLine1": "",
    "addressLine2": "",
    "administrativeAreaName1": "VA",
    "city": { "__typename": "City", "longName": "Herndon" },
    "cityId": 1130374,
    "cityName": "Herndon",
    "country": {
        "__typename": "Country",
        "continent": {
            "__typename": "Continent",
            "code": "NA",
            "id": 5,
            "name": "North America"
        }
    },
    "countryId": 1,
    "countryName": "US",
    "id": 328086,
    "latitude": 38.9694405,
    "longitude": -77.3863907,
    "metroId": 911,
    "officeLocationId": 417894,
    "postalCode": "",
    "stateId": 323
}
```

### Location Field Descriptions:

- `__typename`: Type of the object (indicates it's an employer office address).
- `addressLine1`: First line of the office address (if applicable).
- `addressLine2`: Second line of the office address (if applicable).
- `administrativeAreaName1`: Administrative area name (e.g., state or region).
- `city`: Information about the city.

- `longName`: Full name of the city.
- `cityId`: Unique identifier for the city.
- `cityName`: Name of the city.
- `country`: Information about the country.

- `continent`: Continent information.

- `code`: Continent code (e.g., "NA" for North America).
- `id`: Unique identifier for the continent.
- `name`: Name of the continent.
- `countryId`: Unique identifier for the country.
- `countryName`: Name of the country.
- `id`: Unique identifier for the location.
- `latitude`: Latitude of the office location.
- `longitude`: Longitude of the office location.
- `metroId`: Identifier for the metropolitan area.
- `officeLocationId`: Unique identifier for the office location.
- `postalCode`: Postal code of the office location (if applicable).
- `stateId`: Unique identifier for the state.

### Salary Data Structure

Here's a sample of the salary data structure:

```
{
    "__typename": "AggregatedSalaryEstimatesResult",
    "currency": {
        "__typename": "Currency",
        "code": "USD"
    },
    "jobTitle": {
        "__typename": "JobTitle",
        "id": 30330,
        "text": "Software Development Engineer I"
    },
    "salaryCount": 59651,
    "basePayStatistics": {
        "__typename": "StatisticsResult",
        "percentiles": [
            { "__typename": "Percentile", "ident": "P10", "value": 81706.74 },
            { "__typename": "Percentile", "ident": "P25", "value": 89902.5 },
            { "__typename": "Percentile", "ident": "P50", "value": 99985.34 },
            { "__typename": "Percentile", "ident": "P75", "value": 111199.01 },
            { "__typename": "Percentile", "ident": "P90", "value": 122353.05 }
        ]
    },
    "cashBonusStatistics": {
        "__typename": "StatisticsResult",
        "percentiles": [
            { "__typename": "Percentile", "ident": "P10", "value": 7701.77 },
            { "__typename": "Percentile", "ident": "P25", "value": 9959.19 },
            { "__typename": "Percentile", "ident": "P50", "value": 13278.91 },
            { "__typename": "Percentile", "ident": "P75", "value": 18590.48 },
            { "__typename": "Percentile", "ident": "P90", "value": 24300.41 }
        ]
    },
    "profitSharingStatistics": {
        "__typename": "StatisticsResult",
        "percentiles": []
    },
    "salesCommissionStatistics": {
        "__typename": "StatisticsResult",
        "percentiles": []
    },
    "stockBonusStatistics": {
        "__typename": "StatisticsResult",
        "percentiles": [
            { "__typename": "Percentile", "ident": "P10", "value": 9009.69 },
            { "__typename": "Percentile", "ident": "P25", "value": 11650.46 },
            { "__typename": "Percentile", "ident": "P50", "value": 15533.94 },
            { "__typename": "Percentile", "ident": "P75", "value": 21747.52 },
            { "__typename": "Percentile", "ident": "P90", "value": 28427.12 }
        ]
    },
    "tipsStatistics": {
        "__typename": "StatisticsResult",
        "percentiles": []
    },
    "totalAdditionalPayStatistics": {
        "__typename": "StatisticsResult",
        "percentiles": [
            { "__typename": "Percentile", "ident": "P10", "value": 16711.45 },
            { "__typename": "Percentile", "ident": "P25", "value": 21609.64 },
            { "__typename": "Percentile", "ident": "P50", "value": 28812.85 },
            { "__typename": "Percentile", "ident": "P75", "value": 40337.99 },
            { "__typename": "Percentile", "ident": "P90", "value": 52727.52 }
        ]
    },
    "totalPayStatistics": {
        "__typename": "StatisticsResult",
        "percentiles": [
            { "__typename": "Percentile", "ident": "P10", "value": 98418.19 },
            { "__typename": "Percentile", "ident": "P25", "value": 111512.14 },
            { "__typename": "Percentile", "ident": "P50", "value": 128798.19 },
            { "__typename": "Percentile", "ident": "P75", "value": 151537 },
            { "__typename": "Percentile", "ident": "P90", "value": 175080.57 }
        ]
    }
}
```

### Salary Field Descriptions:

- `__typename`: Type of the object (indicates it's a salary estimate result).
- `currency`: Information about the currency.

- `code`: Currency code (e.g., "USD").
- `jobTitle`: Information about the job title.

- `id`: Unique identifier for the job title.
- `text`: The job title text.
- `salaryCount`: Number of salary reports used to calculate the estimate.
- `basePayStatistics`: Base pay statistics, with percentiles.

- `percentiles`: List of percentiles, each containing:

- `ident`: Percentile identifier (e.g., "P10").
- `value`: Salary value for that percentile.
- `cashBonusStatistics`: Cash bonus statistics, with percentiles.
- `profitSharingStatistics`: Profit sharing statistics, with percentiles.
- `salesCommissionStatistics`: Sales commission statistics, with percentiles.
- `stockBonusStatistics`: Stock bonus statistics, with percentiles.
- `tipsStatistics`: Tips statistics, with percentiles.
- `totalAdditionalPayStatistics`: Total additional pay statistics, with percentiles.
- `totalPayStatistics`: Total pay statistics, with percentiles.

### Job Data Structure

Here's a sample of the job data structure:

```
{
    "__typename": "JobViewHeader",
    "adOrderId": 1136043,
    "advertiserType": "GENERAL",
    "ageInDays": 0,
    "easyApply": false,
    "jobCountryId": 3,
    "jobLink": "/partner/jobListing.htm?pos=101&ao=1136043&s=21&guid=0000019325cb3bb8a1a66253ff87831b&src=GD_JOB_AD&t=ESR&vt=w&cs=1_a9ea494a&cb=1731505896766&jobListingId=1009525751372&jrtk=5-yul1-0-1icismf4vk3en805-5a9bb757085da551&rdserp=true",
    "jobResultTrackingKey": "5-yul1-0-1icismf4vk3en805-5a9bb757085da551",
    "jobTitleText": "Administrative Support III",
    "locationName": "Edson",
    "needsCommission": false,
    "payCurrency": "CAD",
    "payPeriod": "HOURLY",
    "payPeriodAdjustedPay": {
        "__typename": "PayPercentile",
        "p10": 23.529808,
        "p90": 28.6
    },
    "salarySource": "EMPLOYER_PROVIDED",
    "savedJobId": 0,
    "seoJobLink": "https://www.glassdoor.ca/job-listing/administrative-support-iii-alberta-health-services-JV_IC2274362_KO0,26_KE27,50.htm?jl=1009525751372",
    "sponsored": false
}
```

### Job Field Descriptions:

- `__typename`: Type of the object (indicates it's a job posting).
- `adOrderId`: Advertisement order ID associated with the job.
- `advertiserType`: Type of advertiser for the job (e.g., "GENERAL").
- `ageInDays`: Age of the job posting in days.
- `easyApply`: Indicates if the job has an "Easy Apply" option.
- `jobCountryId`: Identifier for the country where the job is located.
- `jobLink`: Link to the job listing on Glassdoor.
- `jobResultTrackingKey`: Tracking key for the job result.
- `jobTitleText`: Title of the job.
- `locationName`: Name of the job location.
- `needsCommission`: Boolean indicating if the job requires commission.
- `payCurrency`: Currency of the job pay (e.g., "CAD").
- `payPeriod`: Pay period for the job (e.g., "HOURLY").
- `payPeriodAdjustedPay`: Adjusted pay for the job, containing percentile data.

- `p10`: Pay at the 10th percentile.
- `p90`: Pay at the 90th percentile.
- `salarySource`: Source of the salary information (e.g., "EMPLOYER_PROVIDED").
- `savedJobId`: Identifier for the saved job.
- `seoJobLink`: SEO-optimized link to the job listing.
- `sponsored`: Indicates if the job is sponsored.

### Overview/Company Data Structure

Here's a complete sample of the overview/company details data structure:

```
{
    "__typename": "Employer",
    "activeStatus": "INACTIVE",
    "approvalStatus": "APPROVED",
    "headquarters": "Leeds, United Kingdom",
    "id": 2437366,
    "shortName": "Glean",
    "size": "51 to 200 Employees",
    "firstNotReassignedEmployerId": 2437366,
    "bestProfile": {
        "__typename": "EmployerProfile",
        "id": 2135934,
        "rowProfile": false
    },
    "legalActionBadges": [],
    "competitors": [],
    "profileByTld": {
        "__typename": "EmployerProfile",
        "id": 2135934,
        "rowProfile": false
    },
    "restOfWorldProfile": {
        "__typename": "EmployerProfile",
        "id": 8404956
    },
    "primaryIndustry": {
        "__typename": "EmployerIndustry",
        "industryId": 200060,
        "industryName": "Computer Hardware Development",
        "sectorId": 10013,
        "sectorName": "Information Technology"
    },
    "awards": [],
    "certifications": [],
    "employerManagedContent": [
        {
            "__typename": "EmployerManagedContent",
            "employerId": 2437366,
            "divisionProfileId": 2135934,
            "isContentPaidForTld": false,
            "featuredVideoLink": null,
            "profileCoverPhoto": null,
            "diversityContent": {
                "__typename": "DiversityAndInclusionContent",
                "programsAndInitiatives": null
            }
        }
    ],
    "website": "https://glean.co/",
    "type": "Company - Private",
    "revenue": "Unknown / Non-Applicable",
    "yearFounded": 2007,
    "officeAddresses": [
        {
            "__typename": "EmployerOfficeAddressEG",
            "id": 154288
        }
    ],
    "overview": {
        "__typename": "EmployerOverview",
        "description": null,
        "mission": null
    },
    "bestPlacesToWork": [],
    "bestLedCompanies": [],
    "coverPhoto": {
        "__typename": "EmployerCoverPhoto",
        "hiResUrl": null
    },
    "counts": {
        "__typename": "EmployerCounts",
        "benefitCount": 4,
        "globalJobCount": {
            "__typename": "EmployerJobCountHolder",
            "jobCount": 1
        },
        "interviewCount": 13,
        "photoCount": 4,
        "reviewCount": 16,
        "salaryCount": 76
    },
    "requirementsComplete": false,
    "parent": null,
    "ratings": {
        "__typename": "DefaultEmployerRatings",
        "diversityAndInclusionRatingCount": 10,
        "overallRating": 4.1
    },
    "squareLogoUrl": "https://media.glassdoor.com/sql/2437366/glean-squareLogo-1658933866089.png",
    "subsidiaries": [],
    "siblings": []
}
```

### Overview Field Descriptions:

- `__typename`: Type of the object (indicates it's an employer)
- `activeStatus`: Current status of the company (e.g., "ACTIVE", "INACTIVE")
- `approvalStatus`: Approval status on Glassdoor
- `headquarters`: Company headquarters location
- `id`: Unique identifier for the company
- `shortName`: Short name or common name of the company
- `size`: Company size range in employees
- `firstNotReassignedEmployerId`: Primary employer ID if company has been reassigned
- `bestProfile`: Best profile information for the company

- `id`: Profile identifier
- `rowProfile`: Boolean indicating if it's a row profile
- `legalActionBadges`: Array of legal actions or badges
- `competitors`: Array of competitor companies
- `profileByTld`: Profile information by top-level domain

- `id`: Profile identifier
- `rowProfile`: Boolean indicating if it's a row profile
- `restOfWorldProfile`: Profile information for rest of world

- `id`: Profile identifier
- `primaryIndustry`: Industry classification information

- `industryId`: Unique identifier for the industry
- `industryName`: Name of the industry
- `sectorId`: Unique identifier for the sector
- `sectorName`: Name of the sector
- `awards`: Array of company awards
- `certifications`: Array of company certifications
- `employerManagedContent`: Content managed by the employer

- `employerId`: Employer identifier
- `divisionProfileId`: Division profile identifier
- `isContentPaidForTld`: Boolean indicating if content is paid
- `featuredVideoLink`: Link to featured video
- `profileCoverPhoto`: Cover photo information
- `diversityContent`: Diversity and inclusion content

- `programsAndInitiatives`: Programs and initiatives information
- `website`: Official company website URL
- `type`: Company type (e.g., "Company - Private", "Company - Public")
- `revenue`: Company revenue information
- `yearFounded`: Year the company was established
- `officeAddresses`: Array of office locations

- `id`: Office location identifier
- `overview`: Company overview information

- `description`: Company description
- `mission`: Company mission statement
- `bestPlacesToWork`: Array of best places to work awards
- `bestLedCompanies`: Array of best-led company awards
- `coverPhoto`: Company cover photo information

- `hiResUrl`: High-resolution photo URL
- `counts`: Various counts related to company presence on Glassdoor

- `benefitCount`: Number of reported benefits
- `globalJobCount`: Number of active job listings
- `interviewCount`: Number of interview reviews
- `photoCount`: Number of company photos
- `reviewCount`: Number of company reviews
- `salaryCount`: Number of salary reports
- `requirementsComplete`: Boolean indicating if company requirements are complete
- `parent`: Parent company information (if any)
- `ratings`: Company ratings information

- `diversityAndInclusionRatingCount`: Number of diversity and inclusion ratings
- `overallRating`: Overall company rating (out of 5)
- `squareLogoUrl`: URL to company's square logo
- `subsidiaries`: Array of subsidiary companies
- `siblings`: Array of sibling companies

### Salaries Data Structure

Here's a sample of the salaries data structure:

```
{
  "__typename": "AggregatedSalaryEstimatesResult",
  "basePayStatistics": {
    "__typename": "StatisticsResult",
    "mean": 111291.67,
    "percentiles": [
      {
        "__typename": "Percentile",
        "ident": "P95",
        "value": 169000
      },
      {
        "__typename": "Percentile",
        "ident": "P50",
        "value": 104000
      }
    ]
  },
  "cashBonusStatistics": {
    "__typename": "StatisticsResult",
    "mean": 13285.71,
    "percentiles": [
      {
        "__typename": "Percentile",
        "ident": "P50",
        "value": 15000
      }
    ]
  },
  "stockBonusStatistics": {
    "__typename": "StatisticsResult",
    "mean": 13285.71,
    "percentiles": [
      {
        "__typename": "Percentile",
        "ident": "P50",
        "value": 15000
      }
    ]
  },
  "currency": {
    "__typename": "Currency",
    "code": "USD",
    "symbol": "$"
  },
  "employer": {
    "__typename": "Employer",
    "id": 1234,
    "name": "Company Name",
    "primaryIndustryId": 200063
  },
  "jobTitle": {
    "__typename": "JobTitle",
    "id": 4279,
    "text": "Software Engineer"
  },
  "payPeriod": "ANNUAL",
  "salaryCount": 120,
  "totalPayStatistics": {
    "__typename": "StatisticsResult",
    "mean": 169184.56,
    "percentiles": [
      {
        "__typename": "Percentile",
        "ident": "P50",
        "value": 145000
      }
    ]
  }
}
```

### Salaries Field Descriptions:

- `__typename`: Type of the object.
- `basePayStatistics`: Statistics on base pay. Includes `mean` and an array of `percentiles` (e.g. `P10`, `P25`, `P50`, `P75`, `P90`).
- `cashBonusStatistics`: Statistics on cash bonus pay, formatted like base pay.
- `stockBonusStatistics`: Statistics on stock bonus pay, formatted like base pay.
- `currency`: Information about the currency.

- `code`: Currency code (e.g., "USD").
- `symbol`: Currency symbol (e.g., "$").
- `employer`: Information about the employer.

- `id`: Unique identifier for the employer.
- `name`: Name of the employer.
- `primaryIndustryId`: ID of the primary industry for the employer.
- `jobTitle`: Information about the job title.

- `id`: Unique identifier for the job title.
- `text`: Name of the job title.
- `payPeriod`: Pay period for the salary (e.g., "ANNUAL", "HOURLY").
- `salaryCount`: Total number of salaries submitted for this estimate.
- `totalPayStatistics`: Statistics on total pay. Includes `mean` and `percentiles`.

### Detailed Salary Data Structure

Returned **in addition** to the aggregated salary item above, but **only when the input URL targets a specific job title** (via the `_KO` slug or `?jobTitleText=`). It is the verbatim payload of Glassdoor's `SalaryDetails_iOS` mobile-graph operation, flattened with the filters that produced it.

```
{
  "operation": "SalaryDetails_iOS",
  "startingUrl": "https://www.glassdoor.co.in/Salary/Tucows-Customer-Service-Representative-Canada-Salaries-EJI_IE6018.0,6_KO7,38_IL.39,45_IN3.htm?experienceLevel=ONE_TO_THREE",
  "filters": {
    "employerID": 6018,
    "employerName": "Tucows",
    "jobTitleText": "Customer Service Representative",
    "location": { "countryId": 3 },
    "locationID": 3,
    "locationType": "COUNTRY",
    "yearsOfExperience": "ONE_TO_THREE"
  },
  "salaryEstimates": {
    "mostRecent": "2026-04-15",
    "estimateSourceName": "TPE",
    "estimateSourceVersion": "v3",
    "salaryCount": 412,
    "queryLocation": { "id": 3, "name": "Canada", "type": "COUNTRY" },
    "results": [
      {
        "__typename": "AggregatedSalaryEstimatesResult",
        "confidence": "HIGH",
        "currency": { "code": "CAD" },
        "employer": { "id": 6018, "name": "Tucows" },
        "jobTitle": { "id": 12345, "gocId": 6789, "text": "Customer Service Representative" },
        "payPeriod": "ANNUAL",
        "basePayStatistics":   { "percentiles": [{ "ident": "P50", "value": 49000 }] },
        "totalPayStatistics":  { "percentiles": [{ "ident": "P50", "value": 53000 }] }
      }
    ]
  },
  "individualSalariesForJobTitle": {
    "totalNumberOfPages": 1,
    "totalNumberOfRecords": 5,
    "currentPageNumber": 1,
    "results": [
      {
        "jobTitle": "Customer Service Representative",
        "annualBasePayAmount": 48500,
        "annualCashBonusAmount": 1200,
        "annualStockBonusAmount": 0,
        "payPeriod": "ANNUAL",
        "reviewDate": "2025-08-12",
        "yearsOfExperience": "ONE_TO_THREE",
        "city":    { "id": 1138227, "name": "Toronto, ON" },
        "country": { "id": 3, "name": "Canada" }
      }
    ]
  },
  "individualSalariesForGoc": { "totalNumberOfRecords": 5, "results": [/* same shape, scoped by GOC */] },
  "relatedJobTitles": [
    {
      "jobTitle": { "id": 23456, "gocId": 6789, "text": "Customer Service Specialist" },
      "totalCompPercentiles": [{ "ident": "P50", "value": 56000 }],
      "payPeriod": "ANNUAL"
    }
  ],
  "demographics": [
    {
      "demographicType": "gender",
      "results": [
        { "demographicValue": "woman", "payPeriod": "ANNUAL", "basePayStatistics": { "count": 23, "mean": 47800 } }
      ]
    }
  ],
  "availableCountries": [{ "id": 1, "name": "United States" }, { "id": 3, "name": "Canada" }],
  "countOnlySearches": 412
}
```

### Detailed Salary Field Descriptions:

- `operation`: Always `"SalaryDetails_iOS"` — distinguishes this item from the standard aggregated salary item above.
- `startingUrl`: The original input URL that produced this record.
- `filters`: Echo of the filters actually sent to Glassdoor.

- `employerID` / `employerName`: Resolved company identifiers.
- `jobTitleText`: The job title harvested from the `_KO` slug or `jobTitleText` query param.
- `location` / `locationID` / `locationType`: Resolved location filter.
- `yearsOfExperience`: One of `LESS_THAN_ONE`, `ONE_TO_THREE`, `FOUR_TO_SIX`, `SEVEN_TO_NINE`, `TEN_TO_FOURTEEN`, `FIFTEEN_PLUS`, or `null` if not set.
- `salaryEstimates`: Aggregated estimates returned by the `aggregatedSalaryEstimates` sub-query, scoped to this job title + experience bucket. Same percentile/statistics shape as the standard salary item.
- `individualSalariesForJobTitle`: Up to 5 most-recent **individual salary submissions** for this exact job title, with city/state/metro/country, base + bonus + stock amounts, and the submitter's experience bucket.
- `individualSalariesForGoc`: Same shape as above but matched on the Glassdoor Occupation Category (broader than the job title — useful for adjacent roles).
- `relatedJobTitles`: Up to 5 related job titles in the same GOC for this employer, with their median total-comp percentile.
- `demographics`: Salary breakdown by demographic dimension (gender, race/ethnicity, etc.) where Glassdoor has enough submissions to report.
- `availableCountries`: Countries where Glassdoor has salary data for this employer × job-title combination — useful for follow-up runs in other geographies.
- `countOnlySearches`: Total number of salary submissions matching the search context (sanity-check counter).

### Benefits Data Structure

Here's a sample of the job data structure:

```
{
    "__typename": "BenefitReview",
    "benefitComments": [
        {
            "__typename": "BenefitComment",
            "benefitCommentResponses": [],
            "benefitReviewId": 10568023,
            "comment": "Decent benefits, 3% match on 401k",
            "createDate": "2024-08-12T21:44:56.127",
            "helpfulVotes": 0,
            "id": 10550093
        }
    ],
    "city": {
        "__typename": "City",
        "name": "Orem, UT"
    },
    "createDate": "2024-08-12T21:44:56.36",
    "currentJob": true,
    "id": 10568023,
    "rating": 4,
    "state": {
        "__typename": "State",
        "name": "Utah"
    },
    "updateDate": "2024-08-12T21:57:03.257",
    "userEnteredJobTitle": "Board Certified Behavior Analyst (BCBA)",
    "companyBenefitStats": {
        "__typename": "BenefitsOverview",
        "benefitsCategoryToStatisticAggregates": [
            {
                "__typename": "BenefitsCategoryToStatisticAggregates",
                "benefitCategory": {
                    "__typename": "BenefitCategory",
                    "id": 0,
                    "name": "Overview"
                },
                "benefitStatisticAggregateList": [
                    {
                        "__typename": "EmployerBenefitStatisticAggregate",
                        "benefit": {
                            "__typename": "Benefit",
                            "id": 0,
                            "name": ""
                        },
                        "benefitRatingDenominator": 3,
                        "benefitRatingNumerator": 11,
                        "verified": false
                    }
                ]
            },
            {
                "__typename": "BenefitsCategoryToStatisticAggregates",
                "benefitCategory": {
                    "__typename": "BenefitCategory",
                    "id": 1,
                    "name": "Insurance, Health & Wellness"
                },
                "benefitStatisticAggregateList": [
                    {
                        "__typename": "EmployerBenefitStatisticAggregate",
                        "benefit": {
                            "__typename": "Benefit",
                            "id": 1,
                            "name": "Health Insurance"
                        },
                        "benefitRatingDenominator": 0,
                        "benefitRatingNumerator": 0,
                        "verified": true
                    }
                ]
            },
            {
                "__typename": "BenefitsCategoryToStatisticAggregates",
                "benefitCategory": {
                    "__typename": "BenefitCategory",
                    "id": 2,
                    "name": "Financial & Retirement"
                },
                "benefitStatisticAggregateList": [
                    {
                        "__typename": "EmployerBenefitStatisticAggregate",
                        "benefit": {
                            "__typename": "Benefit",
                            "id": 14,
                            "name": "Pension Plan"
                        },
                        "benefitRatingDenominator": 0,
                        "benefitRatingNumerator": 0,
                        "verified": false
                    }
                ]
            },
            {
                "__typename": "BenefitsCategoryToStatisticAggregates",
                "benefitCategory": {
                    "__typename": "BenefitCategory",
                    "id": 3,
                    "name": "Family & Parenting"
                },
                "benefitStatisticAggregateList": [
                    {
                        "__typename": "EmployerBenefitStatisticAggregate",
                        "benefit": {
                            "__typename": "Benefit",
                            "id": 23,
                            "name": "Maternity & Paternity Leave"
                        },
                        "benefitRatingDenominator": 1,
                        "benefitRatingNumerator": 2,
                        "verified": false
                    }
                ]
            },
            {
                "__typename": "BenefitsCategoryToStatisticAggregates",
                "benefitCategory": {
                    "__typename": "BenefitCategory",
                    "id": 4,
                    "name": "Vacation & Time Off"
                },
                "benefitStatisticAggregateList": [
                    {
                        "__typename": "EmployerBenefitStatisticAggregate",
                        "benefit": {
                            "__typename": "Benefit",
                            "id": 29,
                            "name": "Vacation & Paid Time Off"
                        },
                        "benefitRatingDenominator": 0,
                        "benefitRatingNumerator": 0,
                        "verified": true
                    }
                ]
            },
            {
                "__typename": "BenefitsCategoryToStatisticAggregates",
                "benefitCategory": {
                    "__typename": "BenefitCategory",
                    "id": 5,
                    "name": "Perks & Discounts"
                },
                "benefitStatisticAggregateList": [
                    {
                        "__typename": "EmployerBenefitStatisticAggregate",
                        "benefit": {
                            "__typename": "Benefit",
                            "id": 34,
                            "name": "Employee Discount"
                        },
                        "benefitRatingDenominator": 0,
                        "benefitRatingNumerator": 0,
                        "verified": false
                    }
                ]
            },
            {
                "__typename": "BenefitsCategoryToStatisticAggregates",
                "benefitCategory": {
                    "__typename": "BenefitCategory",
                    "id": 21,
                    "name": "Professional Support"
                },
                "benefitStatisticAggregateList": [
                    {
                        "__typename": "EmployerBenefitStatisticAggregate",
                        "benefit": {
                            "__typename": "Benefit",
                            "id": 123,
                            "name": "Diversity Program"
                        },
                        "benefitRatingDenominator": 0,
                        "benefitRatingNumerator": 0,
                        "verified": false
                    }
                ]
            }
        ],
        "employerBenefitSummary": null,
        "overallBenefitRating": 3.7,
        "totalBenefitReviews": 4
    }
}
```

### Benefits Field Descriptions:

- `__typename`: Type of the object (indicates it's a benefit review).
- `benefitComments`: Array of comments related to the benefits.

- `benefitCommentResponses`: Array of responses to the benefit comment (if any).
- `benefitReviewId`: Unique identifier for the benefit review.
- `comment`: Text of the benefit comment.
- `createDate`: Date and time when the comment was created.
- `helpfulVotes`: Number of users who found the comment helpful.
- `id`: Unique identifier for the comment.
- `city`: Information about the city where the benefit review was posted.

- `name`: Name of the city.
- `createDate`: Date and time when the benefit review was created.
- `currentJob`: Boolean indicating if the reviewer is a current employee.
- `id`: Unique identifier for the benefit review.
- `rating`: Overall rating of the benefits (1-5 scale).
- `state`: Information about the state where the benefit review was posted.

- `name`: Name of the state.
- `updateDate`: Date and time when the benefit review was last updated.
- `userEnteredJobTitle`: Job title entered by the reviewer (if any).

#### `companyBenefitStats` Field Descriptions:

- `__typename`: Type of the object (indicates it's a benefits overview).
- `benefitsCategoryToStatisticAggregates`: Array of benefit categories and their statistics.

- `benefitCategory`: Information about the benefit category.

- `id`: Unique identifier for the benefit category.
- `name`: Name of the benefit category (e.g., "Insurance, Health & Wellness").
- `benefitStatisticAggregateList`: Array of statistics for specific benefits within the category.

- `benefit`: Information about the specific benefit.

- `id`: Unique identifier for the benefit.
- `name`: Name of the benefit (e.g., "Health Insurance").
- `benefitRatingDenominator`: Denominator used to calculate the benefit rating.
- `benefitRatingNumerator`: Numerator used to calculate the benefit rating.
- `verified`: Boolean indicating if the benefit is verified.
- `employerBenefitSummary`: Summary of the employer's benefits (if available).
- `overallBenefitRating`: Overall rating of the benefits (1-5 scale).
- `totalBenefitReviews`: Total number of benefit reviews.

### Culture/Diversity Data Structure

Here's a sample of the job data structure:

```
{
    "__typename": "DemographicRatings",
    "category": "gender",
    "categoryRatings": [
        {
            "__typename": "DemographicCategoryValueRatings",
            "categoryValue": "man",
            "ratings": null
        },
        {
            "__typename": "DemographicCategoryValueRatings",
            "categoryValue": "woman",
            "ratings": {
                "__typename": "EmployerRatings",
                "reviewCount": 10,
                "overallRating": 3.6,
                "ceoRating": -1,
                "ceoRatingsCount": 0,
                "recommendToFriendRating": 0.8,
                "businessOutlookRating": 0.17,
                "cultureAndValuesRating": 3.7,
                "careerOpportunitiesRating": 2.9,
                "workLifeBalanceRating": 3.7,
                "seniorManagementRating": 3.1,
                "compensationAndBenefitsRating": 2.3,
                "diversityAndInclusionRating": 3.9,
                "diversityAndInclusionRatingCount": 8,
                "ratedCeoId": 1283677,
                "ratedCeo": {
                    "__typename": "Ceo",
                    "id": 1283677,
                    "title": "Chief Executive Officer",
                    "name": "Rachelle Rutherford"
                }
            }
        },
        {
            "__typename": "DemographicCategoryValueRatings",
            "categoryValue": "nonBinary",
            "ratings": null
        }
    ]
}
```

### Culture/Diversity Field Descriptions:

- `__typename`: Type of the object (indicates it's a demographic rating).
- `category`: The demographic category being rated (e.g., "gender", "raceEthnicity", "sexualOrientation", etc.).
- `categoryRatings`: Array of ratings for specific demographic values within the category.

- `__typename`: Type of the object (indicates it's a demographic category value rating).
- `categoryValue`: The specific demographic value (e.g., "man", "woman", "nonBinary").
- `ratings`: Ratings for the demographic value (if available), including:

- `reviewCount`: Number of reviews for the demographic value.
- `overallRating`: Overall rating for the demographic value (0-5 scale).
- `ceoRating`: CEO approval rating (0-5 scale).
- `ceoRatingsCount`: Number of CEO ratings submitted.
- `recommendToFriendRating`: Percentage of respondents recommending the company to a friend (0-1 scale).
- `businessOutlookRating`: Rating for business outlook (0-5 scale).
- `cultureAndValuesRating`: Rating for culture and values (0-5 scale).
- `careerOpportunitiesRating`: Rating for career opportunities (0-5 scale).
- `workLifeBalanceRating`: Rating for work-life balance (0-5 scale).
- `seniorManagementRating`: Rating for senior management (0-5 scale).
- `compensationAndBenefitsRating`: Rating for compensation and benefits (0-5 scale).
- `diversityAndInclusionRating`: Rating for diversity and inclusion (0-5 scale).
- `diversityAndInclusionRatingCount`: Number of diversity and inclusion ratings submitted.
- `ratedCeoId`: Unique identifier for the rated CEO.
- `ratedCeo`: Information about the CEO being rated.

- `__typename`: Type of the object (indicates it's a CEO).
- `id`: Unique identifier for the CEO.
- `title`: Title of the CEO (e.g., "Chief Executive Officer").
- `name`: Name of the CEO.

To use the Overview scraping feature, add "overview" to the `command` parameter when configuring the scraper:

## Support

- For issues or feature requests, please use the [Issues](https://console.apify.com/actors/cAbCkTzBPP0HFO50f/issues) section of this actor.
- If you need customization or have questions, feel free to contact the author:

- Author's website: [https://muhamed-didovic.github.io/](https://muhamed-didovic.github.io/)
- Email: [muhamed.didovic@gmail.com](mailto:muhamed.didovic@gmail.com)
- My Apify Actors/Scrapers: [https://apify.com/memo23](https://apify.com/memo23)

## Additional Services

- Request customization or whole dataset: [muhamed.didovic@gmail.com](mailto:muhamed.didovic@gmail.com)
- If you need anything else scraped, or this actor customized, email: [muhamed.didovic@gmail.com](mailto:muhamed.didovic@gmail.com)
- For API services of this scraper (no Apify fee, just usage fee for the API), contact: [muhamed.didovic@gmail.com](mailto:muhamed.didovic@gmail.com)