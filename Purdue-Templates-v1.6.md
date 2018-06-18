We are happy to announce the latest release of the Official Purdue Web Templates! Some highlights:

## New/Updated Patterns
- Updated header that reflects the new co-brand look
- Updated look of [typography](https://www.purdue.edu/brand/elements/web/pattern-library/typography.php) including headings and pull quote options
- New [button patterns](https://www.purdue.edu/brand/elements/web/pattern-library/button.php)
- New [accordion patterns](https://www.purdue.edu/brand/elements/web/pattern-library/accordion.php)

## Fixes
- Updated the clickable area of the links found within the gold bar.
- Updated the 2nd line of the header, if it is linked, to no longer span across the entire header.

## Improvements
- Use of SVG for signature logo and motto
- Use of official brand font for headings and motto
- Reveal footer column headings at all screen sizes for better user experience

Read the [full details](https://github.com/PurdueMarketingAndMedia/purdueTemplates-2015/releases) on GitHub.
 
## Get Started
We recommend using our stylesheets in the `<head>`. This will ensure you automatically receive any future patches. Then you can add/override any of our styles with another css link or inline styles directly in the `<head>`. You’re smart. We’ll leave it up to you to decide how you want to proceed. 

### 1. Reference the official published stylesheets or update your local project source 
- CSS link in the `<head>`
  - ```<link rel="stylesheet" type="text/css" href="https://www.purdue.edu/purdue/css/pu/*/*-1.6.css" />```
  - `*` is the name of the page type.
  - Valid replacements for `*` are: audience, blank, college, content, deptOffice, and events
  - Please note that linking directly to v-1.6 of our CSS will mean that you automatically receive any patch updates to this version. In the event of a minor or major update (e.g., an update to 1.7 or 2.0) you will need to relink your CSS to that version.

- Update your local repository
  - https://github.com/PurdueMarketingAndMedia/purdueTemplates-2015

### 2. Test
- Publish to dev and check for any errors.
- Pay special attention to:
  - header logo (Purdue signature mark)
  - header identity (divider between Purdue signature mark and site name)
  - footer column titles
  - footer motto
  - [buttons](https://www.purdue.edu/brand/elements/web/pattern-library/button.php) and [accordions](https://www.purdue.edu/brand/elements/web/pattern-library/accordion.php) (since those patterns are now included and may conflict with existing styles you may have added)
- Please report any issues to the [GitHub repository](https://github.com/PurdueMarketingAndMedia/purdueTemplates-2015/issues) or to [online@purdue.edu](mailto:online@purdue.edu)

### 3. Once you are satisfied, deploy your entire site.
 
As a reminder, if you are using our provided setup in Cascade you will receive these updates **automatically**. Woohoo! You will still need to publish and deploy your _**entire**_ site to make the changes live. Additionally, you can easily override any of the default styles at a site-wide or page-specific level.

Special thanks to **Gerry Alvarez**, **Bobby Dorn**, and **Kenny Wilson** for their valued suggestions and contributions. [Join the conversation](https://github.com/PurdueMarketingAndMedia/purdueTemplates-2015/issues) and help us make the next release even better!