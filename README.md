
# DoorDash-WCAG-Eval-Fall-2026-
This thesis contains the files related to my thesis and my WCAG Evaluation of DoorDash, which was conducted between November 8th, 2026 and December 2nd, 2026.

## About
People with disabilities can be restricted in physical transportation, which could limit their access to food. Food delivery services are one of the possible solutions to making food more accessible. However, web accessibility problems can block essential functionality of food delivery web services from those that rely on them. To provide a foundation for making these web services more accessible, my thesis aims to evaluate the accessibility of the popular service DoorDash using the Web Content Accessibility Guidelines (WCAG) 2.2 Level AA and WCAG-EM.

The evaluation isolated samples (pages and views) from the ordering process. These samples are:  
    1. Landing Page (signed out)  
    2. Home Page (signed in)  
    3. Search Results: Pizza  
        R1. Search Results: Mexican  
        R2. Search Results: Steak  
    4. Restaurant Page
    5. Checkout Page
    6. Payment Information Form
    7. 404 Page
    

## File Structure
report/  
&emsp;public-website-of-doordash-inc-evaluation.json              JSON export from the W3 WCAG Report Tool.  
&emsp;public-website-of-doordash-inc-evaluation.html              HTML export from the Report Tool.  

Note: Some files will be included later after consulting my advisor, most notably the actual thesis report.

## How to View The Report
There are two ways to view the tool.

1. Online Report Tool (Recommended)  
  To view the DoorDash report, first download the json report file. Then, go to the W3 WCAG-EM Online Report Tool (https://www.w3.org/WAI/eval/report-tool/). Click the *Open Report* button and import the downloaded json file. Click the *View Report* tab for a general overview, and click the tabs related to each step for an isolated view of that step.  

2. View HTML  
  The `.html` report file can also be viewed directly within a browser. This may be a suboptimal experience over using the Report Tool. 

## Notable Constraints, Limitations, and Directions for Future Work
My thesis was originally aimed at evaluating and comparing multiple food delivery services, namely DoorDash, Uber Eats, and Grubhub. Due to time constraints, this scope was changed to an in-depth analysis of DoorDash. Some samples were omitted based on their importance in the ordering flow. Additionally, the payment process was not tested past entering card details (in other words, submitting an order). Time constraints also led to some pages being omitted from the evaluation.

Limitations are defined within the report itself. These include but are not limited to: location-related content, time-based content, and evaluation conventions (e.g. evaluating 1.4.10 Reflow problems independently of other criteria).

Evaluating and comparing these other services is a possible direction for future work. Other direction for future work can also be an evaluation of DoorDash including the omitted samples, the grocery and retail views, and views after payment. The use of AI and LLMs in testing and evaluating web content is also a possible direction.

## AI Disclosure
Anthropic's Claude (Opus 5.5, Medium) was used to assist in brainstorming and organization, page exploration, inspecting page structure and code in the browser (browser extension), and revising descriptions of observations. All observations and findings are the result of human judgement and manual testing using keyboard navigation and the Non Visual Desktop Access (NVDA) screen reader. Revised wordings were either made or approved by me.