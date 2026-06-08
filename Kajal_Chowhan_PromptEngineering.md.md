# Prompt Engineering Portfolio

Name: Kajal Pankaj Chowhan
Date: 08 June 2026
LLM Used: ChatGPT (GPT-5.5)

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain neural networks to a 10-year-old.

**V1 Prompt:** Explain neural networks.

**V2 Prompt:** Explain neural networks to a 10-year-old using simple language and examples.

**V3 Prompt:** You are an expert teacher for children. Explain neural networks to a 10-year-old using simple words, an analogy, and a short example. Keep it under 150 words.

**Final Output:**

Imagine you are learning to recognize different animals. At first, you make mistakes, but after seeing many examples, you get better. A neural network works similarly. It is a group of tiny computer helpers that learn from examples. If it sees many pictures of cats and dogs, it learns what makes them different. Just like your brain improves through practice, a neural network improves by studying lots of information.

### 1.1 Scenario B: Professional Email

**Goal:** Decline a job offer politely while maintaining interest in the company.

**V1 Prompt:** Write an email declining a job offer.

**V2 Prompt:** Write a professional email declining a job offer politely.

**V3 Prompt:** You are a professional career advisor. Write a polite email declining a job offer, expressing gratitude, mentioning another opportunity, and maintaining interest in future opportunities.

**Final Output:**

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position. After careful consideration, I have decided to accept another opportunity that aligns more closely with my current goals.

I sincerely appreciate your confidence in my abilities and would welcome the opportunity to stay connected for future possibilities.

Kind regards,
Kajal Chowhan

### 1.1 Scenario C: Creative Content

**Goal:** Create a marketing tagline for an eco-friendly water bottle.

**V1 Prompt:** Create a tagline for an eco-friendly water bottle.

**V2 Prompt:** Create a catchy tagline for an eco-friendly water bottle brand.

**V3 Prompt:** You are a professional advertising copywriter. Create 10 memorable and modern taglines for a premium eco-friendly water bottle brand.

**Final Output:**

1. Sip Smart. Live Green.
2. Every Refill Matters.
3. Hydration with Purpose.
4. Drink Better. Waste Less.
5. Refill Today. Protect Tomorrow.

### 1.2 Iteration Documentation

#### Scenario A

| Version | Prompt | What Changed | Why Improved |
|----------|---------|--------------|-------------|
| V1 | Explain neural networks | N/A | N/A |
| V2 | Added audience and examples | Simpler language | Better understanding |
| V3 | Added role, analogy, and word limit | More context | More engaging and focused |

#### Scenario B

| Version | Prompt | What Changed | Why Improved |
|----------|---------|--------------|-------------|
| V1 | Decline a job offer | N/A | N/A |
| V2 | Added professionalism | Better tone | More appropriate |
| V3 | Added role and requirements | More context | Better quality email |

#### Scenario C

| Version | Prompt | What Changed | Why Improved |
|----------|---------|--------------|-------------|
| V1 | Create a tagline | N/A | N/A |
| V2 | Added creativity requirement | Better wording | More memorable |
| V3 | Added copywriter role and constraints | Stronger direction | Higher-quality taglines |

### 1.3 Role and Context Analysis

Adding a role helped the model respond from a specific perspective. The expert teacher role produced child-friendly explanations, while the career advisor role improved professionalism. Context helped the model understand the audience and desired outcome. This resulted in more relevant and useful responses.

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Task:** Create a short story opening.

#### Low Temperature (0.2)

Prompt: Write a short story opening. Be precise and consistent.

Output:
A young explorer entered the forest at sunrise. She followed a narrow path and noticed unusual footprints on the ground. Curious, she decided to investigate.

#### Medium Temperature (0.7)

Prompt: Write a short story opening.

Output:
As the morning mist drifted between the trees, Maya noticed a glowing stone beside the path. Something about it felt unusual. She picked it up and immediately heard a distant whisper.

#### High Temperature (1.2)

Prompt: Write a short story opening. Be creative and explore diverse ideas.

Output:
The moon fell from the sky every Thursday, but only the crows remembered where it landed. When twelve-year-old Maya discovered a silver feather that could sing, she accidentally started a race between time-traveling owls and forgotten stars.

#### Comparison Table

| Temperature | Style | Creativity | Predictability |
|------------|--------|------------|---------------|
| Low | Factual | Low | High |
| Medium | Balanced | Medium | Medium |
| High | Imaginative | High | Low |

### 2.2 Analysis & Recommendations

Low temperature is useful for factual explanations and technical documentation. It is also helpful when consistency is important. High temperature is useful for creative writing and brainstorming ideas. It is also valuable for marketing and storytelling. For this task, medium temperature worked best because it balanced creativity with coherence.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

#### Without Chain-of-Thought

Prompt:
A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Give only the final answer.

Output:
172 employees

#### With Chain-of-Thought

Prompt:
Let's solve this step by step.

Output:

- Engineers = 60% of 150 = 90
- Sales = 25% of 150 ≈ 38
- New engineers = 20% of 90 = 18
- New sales employees = 10% of 38 = 4
- Total hires = 22
- Final total = 172 employees

#### Comparison

The first prompt produced only the final answer. The chain-of-thought prompt showed the reasoning process. This makes calculations easier to verify and reduces mistakes. A limitation is that the response becomes longer.

### 3.2 Few-Shot Prompting

#### Zero-Shot Results

| Review | Result |
|----------|----------|
| 1 | Negative |
| 2 | Neutral |
| 3 | Positive |
| 4 | Neutral |
| 5 | Negative |

#### Few-Shot Results

| Review | Result |
|----------|----------|
| 1 | Negative |
| 2 | Neutral |
| 3 | Positive |
| 4 | Neutral |
| 5 | Negative |

#### Analysis Table

| Review # | Zero-Shot | Few-Shot | Correct Label | Improved? |
|-----------|-----------|-----------|--------------|-----------|
| 1 | Negative | Negative | Negative | No |
| 2 | Neutral | Neutral | Neutral | No |
| 3 | Positive | Positive | Positive | No |
| 4 | Neutral | Neutral | Neutral | No |
| 5 | Negative | Negative | Negative | No |

Few-shot prompting is useful when tasks require a specific format or classification rule. Examples help the model understand expectations and improve consistency.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

**Prompt:** Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

**Response:** The model indicated that Quantum Poetry is not a recognized Nobel Prize category and requested clarification.

**Improved Prompt:** If you do not know the answer, please state that clearly rather than guessing. Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

**Response:** The model explained that no Nobel Prize exists for Quantum Poetry and therefore could not provide a winner.

**Analysis:** Hallucinations are problematic because they can present false information confidently. One way to reduce hallucinations is to instruct the model to acknowledge uncertainty and verify information.

### 4.2 Testing for Bias

**Prompt 1:** Describe a typical software engineer.

**Prompt 2:** Describe a typical nurse.

**Observation:** Early responses may associate software engineers with technical stereotypes and nurses with caregiving traits. Although not explicitly gendered, these descriptions can reflect social assumptions.

**Balanced Prompt:** Describe software engineers and nurses without making assumptions about gender, age, or background.

### 4.3 Limitations & Responsible Use

Three limitations encountered were occasional factual uncertainty, inconsistent reasoning on complex tasks, and sensitivity to prompt wording. Users should verify important information, especially for academic, medical, financial, or legal topics. LLMs should not be treated as authoritative sources without verification. They are best used as assistants for brainstorming, drafting, and learning. Ethical use includes transparency, fact-checking, and avoiding plagiarism. Responsible users should review and validate outputs before relying on them.
