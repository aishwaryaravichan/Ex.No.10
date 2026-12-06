
# EX.NO.11 – PROMPT ENGINEERING SOLUTION FOR SMART AGRICULTURE ADVISOR

**Date:** 06/12/2026  
**Reg. No.:** 212225040013

## AIM

To develop a complete prompt engineering solution for a selected engineering domain using Large Language Models (LLMs). The experiment focuses on identifying a real-world problem, designing and refining prompts, evaluating AI-generated outputs, and considering ethical issues.

## OBJECTIVES

The objectives of this experiment are:

1. To select an engineering domain and identify a real-world problem.
2. To design effective prompts for solving the selected problem.
3. To improve AI responses through iterative prompt refinement.
4. To evaluate AI-generated outputs based on accuracy, relevance, clarity, and usefulness.
5. To identify ethical considerations and limitations of AI-generated suggestions.
6. To prepare a project report, prompt repository, presentation, and demonstration.

## SELECTED ENGINEERING DOMAIN

**Domain:** Agriculture

**Project Title:** Smart Agriculture Advisor

**AI Tool:** ChatGPT

## 1. PROBLEM STATEMENT

Farmers face difficulties in selecting suitable crops, understanding soil conditions, managing irrigation, and identifying basic crop-related problems. They may not always have easy access to agricultural information and expert guidance.

The proposed Smart Agriculture Advisor uses an AI language model to provide general farming guidance based on information supplied by the farmer, such as crop name, soil type, location, weather conditions, and water availability.

The system provides understandable suggestions about crop selection, irrigation planning, soil management, and possible pest or disease concerns.

The AI assistant is designed to support farmers with information and does not replace agricultural experts.

## 2. PROPOSED SOLUTION

The Smart Agriculture Advisor is a prompt-based AI assistant.

The user provides basic agricultural information. The AI analyzes the given details and generates relevant suggestions in a structured format.

### Main Features

1. Crop Selection Assistance
2. Soil Condition Guidance
3. Irrigation Suggestions
4. Weather-Based Farming Guidance
5. Basic Pest and Disease Information
6. Fertilizer Management Guidance
7. Sustainable Farming Suggestions

## 3. PROMPT ENGINEERING PROCEDURE

### Step 1: Problem Analysis

The selected problem is the difficulty farmers face in obtaining simple and relevant farming guidance.

The following information is considered:

- Crop Name
- Soil Type
- Location
- Weather Conditions
- Water Availability
- Farming Method
- Crop Growth Stage

### Step 2: Basic Prompt Design

**Prompt:**

"Give me some farming suggestions for growing crops."

**First Draft Output:**

Farmers should select suitable crops based on soil and climate conditions. They should provide sufficient water, maintain soil fertility, control pests, and monitor crop growth regularly.

**Critique:**

The basic prompt provides only general information. It does not consider the farmer's location, soil type, crop name, or weather conditions. The response is not sufficiently personalized.

### Step 3: Refined Prompt Using Query Decomposition

**Prompt:**

"You are a Smart Agriculture Advisor. Help a farmer by analyzing the following details:

1. Identify the crop requirements.
2. Analyze the given soil type.
3. Consider the weather conditions.
4. Suggest general irrigation practices.
5. Provide soil management suggestions.
6. Explain common pest and disease prevention methods.
7. Provide sustainable farming recommendations.

Present the answer using simple language suitable for farmers."

**Improved Output:**

The farming guidance is divided into different sections:

**Crop Requirements:** Understand the basic requirements of the selected crop.

**Soil Management:** Consider soil type, fertility, and drainage.

**Irrigation:** Suggest water management practices based on crop stage and available water.

**Pest Management:** Explain preventive measures and recommend expert identification when symptoms are unclear.

**Sustainable Farming:** Encourage proper resource usage and environmentally responsible practices.

**Critique:**

Query decomposition improves the organization of the response. Each farming activity is explained separately, making the information easier to understand.

### Step 4: Decision-Making Prompt

**Prompt:**

"A farmer has three possible crops: Rice, Groundnut, and Millets. Select the most suitable crop based on the provided soil type, local climate, water availability, and growing season. Explain the advantages and limitations of the selected crop. If the information is insufficient, ask for the missing details instead of making an unsupported recommendation."

**Sample AI Decision Output:**

The AI compares the three crops using the available agricultural information.

| Selection Factor | Details |
|---|---|
| Soil Type | Considered |
| Climate | Considered |
| Water Availability | Considered |
| Growing Season | Considered |
| Crop Suitability | Requires local verification |

**Decision:**

The AI should recommend a crop only when sufficient information is available. The final decision must be checked with local agricultural experts.

### Step 5: Answer Engineering Prompt

**Prompt:**

"Prepare a professional agricultural advisory report based on the farmer's details. Use the following structure:

1. Farmer Information
2. Crop Details
3. Soil Analysis
4. Weather Considerations
5. Irrigation Suggestions
6. Soil Management
7. Pest and Disease Prevention
8. Sustainable Farming Practices
9. Precautions
10. Conclusion

Use simple English, clear headings, and short paragraphs. Avoid unsupported facts and exact chemical dosage recommendations."

**Improved Output Structure:**

The AI generates a structured agricultural report with separate sections for crop requirements, soil management, irrigation, pest prevention, and precautions.

### Step 6: Prompt Iteration

The initial prompt is improved by adding more specific instructions.

**Iteration 1 – Basic Prompt**

"Give farming suggestions."

**Observation:** The response is general and lacks important details.

**Iteration 2 – Detailed Prompt**

"Give farming suggestions for a farmer growing groundnut in red soil. Consider water availability and weather conditions."

**Observation:** The response becomes more relevant to the selected crop and soil type.

**Iteration 3 – Context-Based Prompt**

"You are an agricultural advisor. Provide general farming guidance for a farmer growing groundnut in red soil. Consider location, season, weather, water availability, and crop growth stage. Organize the answer into soil management, irrigation, pest prevention, and sustainable practices. Ask questions if important information is missing."

**Observation:** The response becomes more structured and context-aware.

**Final Iteration:**

"Act as a responsible Smart Agriculture Advisor. Analyze the farmer's crop, soil, location, season, weather, water availability, and crop growth stage. Provide clear and practical general suggestions for crop management, irrigation, soil health, and pest prevention. Explain the reason behind each suggestion. Mention uncertainties, avoid unsupported pesticide or fertilizer dosage recommendations, and advise consulting local agricultural experts before making important farming decisions."

**Result of Iteration:**

- Improved relevance.
- Better organization.
- More context-based suggestions.
- Clearer explanations.
- Better attention to safety and accuracy.

### Step 7: Fact-Checking Prompt

**Prompt:**

"Review the agricultural suggestions generated for the farmer. Identify statements that require verification. Do not present uncertain information as confirmed facts. Mention which details should be checked using reliable agricultural sources or local experts."

**Fact Check List:**

| Information | Verification Required |
|---|---|
| Crop suitability | Verify local soil and climate conditions |
| Irrigation requirements | Check crop stage and local water conditions |
| Fertilizer recommendations | Verify through soil testing and expert advice |
| Pest identification | Confirm symptoms with an agricultural expert |
| Weather information | Check reliable weather forecasts |
| Crop disease management | Verify using trusted agricultural sources |

### Step 8: Semantic Filtering Prompt

**Prompt:**

"Filter the generated agricultural advice for a farmer audience. Use simple language and practical explanations. Remove unnecessary technical terms, repeated information, unsupported claims, and unsafe recommendations. Keep the response relevant to the farmer's crop and location."

**Filtered Result:**

The final response becomes:

- Simple and understandable.
- Relevant to the farmer's requirements.
- Properly organized.
- Free from unnecessary technical language.
- More careful about uncertain information.
- Suitable for general agricultural guidance.

## 4. FINAL PROJECT OUTPUT

### Smart Agriculture Advisor – Sample Advisory Report

**Sample Farmer Details:**

| Field | Input |
|---|---|
| Crop | Groundnut |
| Soil Type | Red Soil |
| Location | Tamil Nadu |
| Water Availability | Limited |
| Farming Method | Traditional Farming |

### 1. Crop Information

Groundnut is an agricultural crop whose growth depends on suitable soil conditions, climate, and water management.

### 2. Soil Management

- Check soil fertility through soil testing.
- Maintain proper soil drainage.
- Follow suitable soil preparation methods.
- Add organic matter based on local recommendations.

### 3. Irrigation Guidance

- Monitor soil moisture regularly.
- Avoid unnecessary water usage.
- Consider crop growth stage before irrigation.
- Follow local agricultural recommendations.

### 4. Pest and Disease Management

- Observe plants regularly for unusual symptoms.
- Maintain field cleanliness.
- Identify pests before selecting control measures.
- Consult an agricultural expert for treatment recommendations.

### 5. Sustainable Farming

- Use water efficiently.
- Maintain soil health.
- Avoid excessive fertilizer usage.
- Follow environmentally responsible farming practices.

### 6. Precautions

- Soil conditions should be confirmed through testing.
- Weather information should be checked regularly.
- Fertilizer and pesticide decisions require expert verification.
- AI-generated information should not be treated as a guaranteed agricultural recommendation.

**Note:** This is an illustrative sample output. Actual recommendations must be based on verified local agricultural conditions.

## 5. AI OUTPUT EVALUATION

The generated output is evaluated using the following criteria:

| Evaluation Criteria | Description |
|---|---|
| Accuracy | Whether the information is factually correct |
| Relevance | Whether the answer matches the farmer's requirements |
| Clarity | Whether the response is easy to understand |
| Completeness | Whether all required sections are covered |
| Practicality | Whether the suggestions are useful in real situations |
| Safety | Whether the response avoids unsafe recommendations |

### Evaluation Observation

The basic prompt generated general farming information. The refined prompt provided more structured and relevant guidance. Adding farmer details improved the response, while fact-checking and semantic filtering helped identify uncertain information and remove unnecessary content.

## 6. ETHICAL CONSIDERATIONS

The following ethical considerations are important when developing the Smart Agriculture Advisor:

1. **Accuracy:** Agricultural suggestions must be checked before implementation.
2. **Data Privacy:** Farmer details and personal information must be protected.
3. **Bias:** The AI should not provide unfair or unsuitable suggestions based on incomplete information.
4. **Transparency:** Users should know that the suggestions are AI-generated.
5. **Human Supervision:** Important agricultural decisions should involve qualified agricultural experts.
6. **Environmental Safety:** Recommendations should encourage responsible use of water, fertilizers, and pesticides.
7. **Accessibility:** Information should be provided in simple language that farmers can understand.

## 7. PROMPT REPOSITORY

The following prompts are stored for reuse in the Smart Agriculture Advisor project.

### Prompt 1 – Crop Selection

"Act as an agricultural advisor. Help the farmer identify suitable crops based on soil type, location, climate, season, and water availability. Ask for missing details before making suggestions."

### Prompt 2 – Soil Management

"Provide general soil management guidance based on the farmer's soil type and selected crop. Explain soil testing, drainage, and soil health practices in simple language."

### Prompt 3 – Irrigation Planning

"Suggest general irrigation management practices based on crop name, growth stage, soil type, and water availability. Avoid giving exact schedules without sufficient local information."

### Prompt 4 – Pest Identification

"Explain possible reasons for the crop symptoms described by the farmer. Mention that the identification is uncertain without proper inspection and recommend expert verification."

### Prompt 5 – Sustainable Farming

"Suggest environmentally responsible farming practices that help maintain soil health, reduce water wastage, and support sustainable agriculture."

### Prompt 6 – Final Agricultural Report

"Prepare a complete agricultural advisory report using the farmer's details. Include crop information, soil management, irrigation, pest prevention, sustainable practices, precautions, and a conclusion. Use simple language and mention information that requires expert verification."

## 8. PRESENTATION OUTLINE

The project presentation can be organized into the following slides:

1. **Title Slide:** Smart Agriculture Advisor.
2. **Problem Statement:** Challenges faced by farmers.
3. **Proposed Solution:** AI-based agricultural guidance.
4. **Prompt Design:** Basic and refined prompts.
5. **Prompt Iteration:** Improvements made to prompts.
6. **AI Output Evaluation:** Accuracy, relevance, clarity, and safety.
7. **Ethical Considerations:** Privacy, transparency, and human supervision.
8. **Conclusion:** Benefits and future scope.

## 9. DEMONSTRATION

The Smart Agriculture Advisor can be demonstrated using ChatGPT.

**Demonstration Steps:**

1. Open ChatGPT.
2. Enter the basic agriculture prompt.
3. Observe the initial response.
4. Enter the refined prompt with farmer details.
5. Compare the basic and refined outputs.
6. Use the fact-checking prompt.
7. Generate the final agricultural advisory report.
8. Explain the ethical precautions.

**Sample Demonstration Input:**

"I am a farmer in Tamil Nadu. I want to grow groundnut in red soil. Water availability is limited. Give me general farming guidance."

**Expected Demonstration Output:**

The AI provides organized information about soil management, irrigation practices, crop monitoring, pest prevention, and sustainable farming.

## 10. COMPARISON OF PROMPT VERSIONS

| Prompt Version | Characteristics | Output Quality |
|---|---|---|
| Basic Prompt | General farming instruction | Basic |
| Refined Prompt | Includes crop and soil details | Better |
| Query Decomposition | Divides farming tasks into sections | Well organized |
| Decision Making | Compares possible crop choices | More focused |
| Answer Engineering | Defines report structure | More structured |
| Fact Checking | Identifies information requiring verification | More reliable |
| Semantic Filtering | Removes irrelevant content | More concise |
| Combined Prompt | Uses multiple techniques | More complete |

## 11. OBSERVATION

The experiment demonstrated that prompt engineering improves the quality of AI-generated agricultural guidance.

The basic prompt produced general farming suggestions. Adding crop, soil, location, and water availability improved the relevance of the output.

Query decomposition improved organization, while decision-making prompts helped compare alternatives. Fact-checking and semantic filtering improved the reliability and clarity of the generated information.

Ethical instructions helped ensure that the AI assistant provided general guidance without replacing agricultural experts.

## 12. RESULT

The experiment was successfully completed by selecting Agriculture as the engineering domain and developing a Smart Agriculture Advisor using prompt engineering techniques.

Basic, refined, and advanced prompts were created and evaluated. The final solution generated structured agricultural guidance based on farmer-provided information.

The project also included prompt iteration, AI output evaluation, ethical considerations, a reusable prompt repository, presentation outline, and demonstration procedure.

## 13. CONCLUSION

This experiment demonstrated how prompt engineering can be used to develop an AI-based solution for a real-world engineering problem.

The Smart Agriculture Advisor provides general farming guidance based on crop details, soil conditions, weather, and water availability. Iterative prompt refinement improved the relevance, clarity, and organization of the generated responses.

The experiment also highlighted the importance of fact-checking, data privacy, transparency, environmental safety, and human supervision.

Therefore, prompt engineering can be effectively used to develop responsible AI-assisted solutions in agriculture and other engineering domains.

## 14. LEARNING OUTCOMES

After completing this experiment, the following skills were gained:

1. Identifying real-world problems in an engineering domain.
2. Designing effective prompts for AI applications.
3. Applying prompt refinement and iteration techniques.
4. Evaluating AI-generated responses.
5. Identifying ethical issues in AI-based solutions.
6. Creating a reusable prompt repository.
7. Preparing a project report and presentation.
8. Demonstrating an AI-assisted solution.

## FINAL DELIVERABLES

1. **Complete Project Report:** Documentation of the Smart Agriculture Advisor.
2. **Prompt Repository:** Collection of basic, refined, and advanced prompts.
3. **Presentation:** Slides explaining the problem, solution, and results.
4. **Demonstration:** Live demonstration of the AI assistant using ChatGPT.

## OUTPUT

Successfully designed and evaluated a prompt engineering solution for the Agriculture domain through the Smart Agriculture Advisor project.
