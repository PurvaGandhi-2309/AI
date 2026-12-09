## Module 2: Company and Account Management

<p align="center">
  <img src="./Company-management.png" alt="Company and Account Management" width="600" />
</p>

**Core business module**

### 2.1 What is this module?
This module maintains information about potential customer companies.

In B2B, the main target is a business organization, not just an individual person.

---

## Module 3: Contact and Lead Management

<p align="center">
  <img src="./contact-and-lead.png" alt="Contact and Lead Management" width="600" />
</p>

### 3.1 First understand Contact vs Lead
This is one of the most important concepts in the entire project.

* **Contact** = A person associated with a company.
* **Lead** = A potential sales opportunity that your business wants to pursue.

#### Example:
**ABC Jewellery** is interested in your ERP software. Its employees are:

| Person | Designation |
| :--- | :--- |
| Rahul Sharma | CEO |
| Amit Verma | Marketing Manager |
| Priya Patel | IT Manager |

* These three people are **Contacts**.
* Suppose Rahul enquires about purchasing your ERP software—that sales opportunity becomes a **Lead**.

---

## Module 4: Website Activity and Visitor Tracking

**Data collection module**

### 4.1 What is this module?
This module records what visitors do on your demonstration business website.

Suppose you have a separate website for your Jewellery ERP product and a potential customer visits it. You want to know:
* Which page did they visit?
* Did they check product features?
* Did they view pricing?
* Did they download your brochure?
* Did they submit an enquiry?
* Did they visit repeatedly?

This module collects those activities and sends them to MarketPulse.

<p align="center">
  <img src="./website-tracking.png" alt="Website Tracking Flow" width="600" />
</p>

---

## Module 5: Buying Intent Scoring Engine

**Core intelligence module**

### 5.1 What is Buying Intent?
Buying intent means how interested a company is in purchasing your product or service.

Imagine two companies visiting your Jewellery ERP website:

* **Company A – ABC Jewellery**
  * Visited homepage.
  * Viewed product page.
  * Viewed pricing page.
  * Downloaded brochure.
  * Submitted contact form.
* **Company B – Royal Gold**
  * Only visited homepage.

Obviously, **ABC Jewellery** is more interested. MarketPulse identifies this automatically using a **Buying Intent Scoring Engine**.

### 5.2 How does scoring work?
Your documentation defines the following scoring rules:

| Website activity | Score |
| :--- | :--- |
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visits | +10 |

The backend adds points when activities are recorded.

### 5.3 Example calculation
**ABC Jewellery** performs:

| Activity | Points |
| :--- | :--- |
| Homepage visit | 5 |
| Product page visit | 10 |
| Pricing page visit | 20 |
| Brochure download | 15 |
| Contact form submission | 30 |
| **Total** | **80** |

Therefore, its intent score is **80**.

### 5.4 Intent classification

| Score | Classification |
| :--- | :--- |
| 0–39 | Low Intent |
| 40–69 | Medium Intent |
| 70–100 | High Intent |

<p align="center">
  <img src="./Intent-Score.png" alt="Intent Score" width="600" />
</p>

---

## Module 6: Marketing Campaign Management

<p align="center">
  <img src="./Marketing-Campaign.png" alt="Marketing Campaign" width="600" />
</p>

**Marketing module**

### 6.1 What is this module?
This module helps marketing managers create campaigns and target the right companies.

Suppose your business sells Jewellery ERP software. Instead of targeting every company, you want to target:
* **Industry:** Jewellery
* **Location:** India
* **Intent score:** 60 or above
* **Company size:** Medium or Large

MarketPulse identifies companies matching these conditions. This is called **Audience Segmentation**.

### 6.2 What is a Marketing Campaign?
A campaign is a planned marketing activity intended to promote a product or service to a specific audience.

#### Example: Jewellery ERP Promotion 2026

| Campaign field | Value |
| :--- | :--- |
| Name | Jewellery ERP Promotion |
| Industry | Jewellery |
| Location | India |
| Minimum Intent Score | 60 |
| Company Size | Medium, Large |
| Status | Active |
| Start Date | 10 December |
| End Date | 31 December |

### 6.3 What is Audience Segmentation?
Audience segmentation means dividing potential customers into groups based on their characteristics.
