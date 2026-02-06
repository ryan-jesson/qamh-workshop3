# Mental Health AI Chatbot Survey
## Data Dictionary & Methodology

**Dataset:** mental_health_ai_survey_data.csv  
**Total Responses:** 275  
**Purpose:** QAMH Workshop 3 - Simulated policy consultation activity

---

## Survey Context

This dataset simulates responses to a government consultation on whether AI chatbots should be used as mental health therapy tools. Respondents were asked to rate their agreement with 10 statements on a 5-point Likert scale (1 = Strongly Disagree, 5 = Strongly Agree).

---

## Demographic Variables

### Respondent_ID
- **Type:** Integer
- **Range:** 1-275
- **Description:** Unique identifier for each survey respondent

### Stakeholder_Category
- **Type:** Categorical
- **Values:**
  - Clinical Psychologist (n=20)
  - General Practitioner (n=10)
  - Peer Support Worker (n=15)
  - Community Member (rural) (n=100)
  - Community Member (metro) (n=100)
  - Mental Health NGO Representative (n=15)
  - Lived Experience Advocate (n=15)
- **Description:** Primary stakeholder group of the respondent

### Gender
- **Type:** Categorical
- **Values:** Male, Female, Non-binary, Prefer not to say
- **Distribution:** Female (47.6%), Male (45.1%), Non-binary (4.4%), Prefer not to say (2.9%)

### Age_Group
- **Type:** Categorical
- **Values:** 18-29, 30-44, 45-59, 60+
- **Distribution:** 30-44 (40.0%), 45-59 (27.6%), 18-29 (20.0%), 60+ (12.4%)
- **Note:** Professional stakeholders skew older; rural community skews older than metro

### Geographic_Location
- **Type:** Categorical
- **Values:** Major city, Regional center, Rural/remote
- **Distribution:** Major city (54.5%), Rural/remote (37.8%), Regional center (7.6%)

### MH_Service_Experience
- **Type:** Categorical
- **Values:** Never accessed, Accessed in past, Currently accessing, Prefer not to say
- **Description:** Personal history of accessing mental health services
- **Note:** Peer workers and lived experience advocates have 100% "Accessed in past" or "Currently accessing"

### Professional_Role
- **Type:** Categorical
- **Values:** 
  - Clinical practice
  - Service management/leadership
  - Policy/advocacy
  - Peer support/lived experience workforce
  - NA (for community members)
- **Description:** Professional role for stakeholder groups with professional affiliations

---

## Survey Questions (Likert Scale: 1-5)

### Q1_Trust_Accuracy
**Question:** "I trust AI chatbots to provide accurate mental health information"
- **Measures:** Baseline trust in AI accuracy
- **Expected Pattern:** Clinicians more skeptical (M ≈ 2.3-2.5), community more neutral (M ≈ 2.9-3.1)

### Q2_Access_Benefit
**Question:** "AI chatbots could be helpful for people who cannot access face-to-face mental health services"
- **Measures:** Pragmatic/access perspective
- **Expected Pattern:** Rural community highest (M ≈ 4.2), reflecting access barriers

### Q3_Personal_Comfort
**Question:** "I would feel comfortable using an AI chatbot to discuss my own mental health concerns"
- **Measures:** Personal acceptability
- **Expected Pattern:** Metro community slightly higher (M ≈ 3.2), professionals lower (M ≈ 2.4-2.6)

### Q4_Human_Alongside
**Question:** "AI chatbots should only be used alongside human mental health professionals, not as replacements"
- **Measures:** Boundary-setting around appropriate scope
- **Expected Pattern:** Strong agreement across all groups (M ≈ 4.0-4.6), especially clinicians

### Q5_Privacy_Concern
**Question:** "I am concerned about privacy and data security when using AI chatbots for mental health"
- **Measures:** Privacy/security risk perception
- **Expected Pattern:** High concern across groups (M ≈ 3.7-4.3), slightly lower in rural areas

### Q6_Stigma_Reduction
**Question:** "AI chatbots could reduce stigma by providing anonymous mental health support"
- **Measures:** Perceived stigma-reduction benefit
- **Expected Pattern:** **SPECIAL FEATURE - Rural males rate this highest (M ≈ 4.3)**, reflecting gendered stigma patterns
- **Key Finding:** Rural males: 4.31, Rural females: 3.88, Metro community: 3.55

### Q7_Crisis_Harm_Worry
**Question:** "I worry that AI chatbots might give harmful advice in a mental health crisis"
- **Measures:** Safety/crisis risk perception
- **Expected Pattern:** High concern especially from clinicians (M ≈ 4.5), moderate from community (M ≈ 3.9-4.0)

### Q8_Mild_Symptoms
**Question:** "AI chatbots could help people learn to manage mild anxiety or stress"
- **Measures:** Acceptability for specific/lower-acuity use cases
- **Expected Pattern:** Moderate-high agreement (M ≈ 3.6-3.9) across groups

### Q9_Less_Valuable
**Question:** "Mental health support from AI chatbots would be less valuable than support from a human"
- **Measures:** Comparative value judgment
- **Expected Pattern:** High agreement across groups (M ≈ 3.9-4.4)

### Q10_Regulation
**Question:** "The government should regulate AI chatbots used for mental health support"
- **Measures:** Governance/oversight perspective
- **Expected Pattern:** Very high agreement across all groups (M ≈ 4.3-4.7)

---

## Embedded Analytical Signals

The dataset contains several intentional patterns designed to support rich analysis:

### 1. **Professional-Community Divide**
- Clinicians show higher skepticism (Q1, Q3 lower) but strong protective instincts (Q4, Q7, Q10 higher)
- Community members show more pragmatism (Q2 higher, especially rural)

### 2. **Rural-Metro Differences**
- Rural respondents rate access benefits higher (Q2)
- Rural respondents show lower privacy concerns (Q5)
- Metro respondents show slightly higher personal comfort (Q3)

### 3. **The Rural Male Effect (Q6)**
- Rural males show distinctly higher agreement that AI could reduce stigma (M = 4.31)
- This is the most prominent demographic interaction effect in the dataset
- Suggests gendered experiences of mental health stigma in rural contexts

### 4. **Consensus Areas**
- Q4 (human oversight needed): Near-universal agreement
- Q10 (regulation needed): Strong cross-stakeholder consensus
- Q7 (crisis safety concerns): Broadly shared worry

### 5. **Tension Points**
- Q1 (trust): Shows professional-lay divide
- Q3 (personal use): Shows significant hesitation even among those who see value
- Q9 (comparative value): Acknowledges limitations while Q2, Q8 show potential benefits

---

## Suggested Analytical Tasks for Workshop Participants

**Basic Analysis:**
1. Calculate mean responses by stakeholder category for each question
2. Identify which questions show highest/lowest overall agreement
3. Find which stakeholder groups are most/least supportive overall

**Intermediate Analysis:**
4. Compare rural vs metro community responses - what patterns emerge?
5. Analyze Q6 specifically by gender and location - what does this reveal?
6. Create composite scores (e.g., "opportunity perception" = mean of Q2, Q6, Q8)
7. Which questions show the biggest differences between professional and community respondents?

**Advanced Analysis:**
8. Cross-tabulate Q5 (privacy concerns) with Q3 (personal comfort) - what's the relationship?
9. Do age patterns differ between stakeholder groups?
10. What synthesis emerges: where is there consensus vs. tension in community views?

**Synthesis for Policy Submission:**
11. What are the 3-5 key themes that emerge from this data?
12. How would different stakeholder priorities shape policy recommendations?
13. What governance safeguards would address the concerns revealed in Q5, Q7, Q10?
14. How might implementation differ for rural vs metro contexts based on Q2, Q6 patterns?

---

## Technical Notes

**Data Generation Method:** Synthetic data generated using Python with controlled distributions to reflect realistic stakeholder response patterns. Random seed = 42 for reproducibility.

**Variance:** Individual responses include realistic variance (SD ≈ 0.5-1.0 depending on question) around group means to simulate natural response heterogeneity.

**Missing Data:** None. All 275 respondents completed all questions.

**Scale:** All Likert items use consistent 1-5 scale where 1 = Strongly Disagree and 5 = Strongly Agree.

---

## Using This Dataset with LLMs

Workshop participants can use LLMs to:
- **Load and describe the data:** "Read this CSV and summarize the demographic composition"
- **Calculate statistics:** "What's the mean response for Q2 broken down by stakeholder group?"
- **Identify patterns:** "Which questions show the biggest variation across groups?"
- **Generate visualizations:** "Create a bar chart comparing Q6 responses by gender and location"
- **Interpret findings:** "What does the rural male Q6 pattern suggest about stigma and help-seeking?"
- **Cross-reference with research:** "Given these survey patterns, what do the research papers suggest about implementation considerations?"

The dataset is structured to reward both quantitative analysis (means, distributions, group comparisons) and qualitative interpretation (what do these patterns mean for policy?).
