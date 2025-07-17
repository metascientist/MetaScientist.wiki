## **Table of Contents**

* 1\. System Overview  
  * 1.1 Purpose and Core Functionality  
  * 1.2 Target Use Case and Audience  
* 2\. General Usage Guide  
  * 2.1 Getting Started  
  * 2.2 Overall Workflow  
  * 2.3 Navigation  
* 3\. Stage-by-Stage Breakdown  
  * 3.1 Phase 1: Hypothesis Generation  
    * 3.1.1 Step 1: High-Level Hypothesis Generation  
    * 3.1.2 Step 2: High-Level Hypothesis Refinement  
    * 3.1.3 Step 3: Inductive Bias Extraction  
    * 3.1.4 Step 4: Fine-grained Hypothesis Generation  
  * 3.2 Phase 2: 3D Structure Synthesis  
    * 3.2.1 Step 5: 3D Structure Generation  
    * 3.2.2 Step 6: Structure Refinement  
* 4\. User Interface Reference  
  * 4.1 Sidebar Elements  
  * 4.2 Main Interface Elements  
  * 4.3 Chat Interface  
* 5\. Demo Examples  
  * 5.1 Demo 1: Weight Minimization Problem  
  * 5.2 Demo 2: Auxetic Materials  
  * 5.3 Demo 3: Damage Tolerant Metamaterials

## **1\. System Overview**

### **1.1 Purpose and Core Functionality**

MetaScientist is a human-AI synergistic framework designed to facilitate and accelerate the discovery of novel mechanical metamaterials. The system combines advanced AI capabilities with expert oversight through a human-in-the-loop approach.

Core functionalities include:

* Generation of scientifically sound research hypotheses  
* Extraction of inductive biases from existing literature  
* Development of detailed lattice structure designs  
* Synthesis of 3D lattice structures based on the generated hypotheses  
* Refinement of structures to optimize mechanical properties

MetaScientist addresses the key challenges faced by researchers in metamaterial design, including the exponential growth of domain knowledge and the resource-intensive nature of the design process.

### **1.2 Target Use Case and Audience**

**Primary Audience:**

* Researchers in mechanical metamaterials  
* Materials scientists and engineers  
* Academic and industrial R\&D professionals

**Use Cases:**

* Exploration of novel metamaterial concepts and designs  
* Generation of hypotheses for specific mechanical property (elastic) requirements  
* Acceleration of the metamaterial design workflow  
* Educational tool for understanding structure-property relationships in mechanical metamaterials

The system is particularly valuable for researchers seeking to 1) develop novel metamaterail ideas and 2) design metamaterials with specific properties (such as high stiffness and negative Poisson's ratio) while minimizing the time and resources traditionally required for the discovery process.

## **2\. General Usage Guide**

### **2.1 Getting Started**

1. **Login:**

   * Enter a unique username on the login screen  
   * Click "Login" to access the application  
2. **Select Foundation Model:**

   * In the sidebar, select your preferred backbone model:  
     * **OpenAI-GPT**: A general-purpose foundation model  
     * **FT-LLM**: A fine-tuned Llama or Qwen model trained on over 4,000 research papers and 500 books in the field of mechanical metamaterials  
3. **Choose Research Approach:**

   * Select a preset demo from the dropdown or  
   * Create a customized input by entering your own research question

### **2.2 Overall Workflow**

MetaScientist follows a structured workflow divided into two primary phases:

**Phase 1: Hypothesis Generation**

1. Generate high-level hypothesis based on specific research question  
2. Refine hypothesis through expert feedback  
3. Extract inductive bias from literature  
4. Generate fine-grained hypothesis with specific parameters

**Phase 2: 3D Structure Synthesis** 

5. Generate 3D lattice structure based on the hypothesis   
6. Refine structure to optimize mechanical properties

At each stage, you'll have the opportunity to provide feedback, evaluate outputs, and guide the system toward more effective solutions.

### **2.3 Navigation**

* **Progress through stages**: Use the "Next Step" buttons at the bottom of each page to advance to the subsequent stage  
* **Return to previous stages**: Currently, the system follows a linear workflow. To revisit previous stages, you would need to restart the process  
* **Sidebar access**: Use the sidebar for model selection, viewing interaction history, and accessing specialized refinement controls in later stages

## **3\. Stage-by-Stage Breakdown**

### **3.1 Phase 1: Hypothesis Generation**

#### **3.1.1 Step 1: High-Level Hypothesis Generation**

**Purpose:**  
 Initiate the research process by generating a high-level conceptual hypothesis that addresses your research question.

**Interface Elements:**

* Backbone model selector (sidebar)  
* Preset demo selector (dropdown)  
* Research question input field  
* "Generate Hypothesis" button

**Operation:**

1. Select a backbone foundation model in the sidebar  
2. Either:  
   * Choose a preset demo from the dropdown, or  
   * Enter your own research question in the text area  
3. Click "Generate Hypothesis" to proceed

**Expected Output:**  
 The system will transition to Step 2 where it displays the generated high-level hypothesis.

#### **3.1.2 Step 2: High-Level Hypothesis Refinement**

**Purpose:**  
 Refine the initial hypothesis through expert feedback and additional reference materials.

**Interface Elements:**

* Generated hypothesis display  
* Chat interface for discussion with AI assistant  
* Feedback text area  
* Paper URL/upload section  
* Additional textual material input  
* "Submit Feedback" button  
* "Next Step: Inductive Bias Extraction" button

**Operation:**

1. Review the generated hypothesis  
2. Use the chat interface to discuss the hypothesis with the AI assistant  
3. Provide feedback in the designated text area  
4. Optionally:  
   * Add relevant paper URLs or upload PDF files  
   * Include additional textual material  
5. Click "Submit Feedback" to generate a refined hypothesis  
6. When satisfied, click "Next Step: Inductive Bias Extraction"

**Expected Output:**  
 The system will display both the original and refined hypotheses for comparison. After refinement, you can proceed to the next stage.

#### **3.1.3 Step 3: Inductive Bias Extraction**

**Purpose:**  
 Extract and leverage relevant knowledge from literature to inform the hypothesis development.

**Interface Elements:**

* Retrieved papers display (expandable sections)  
* Retrieved textual materials display (expandable sections)  
* Delete buttons for each retrieved item  
* Keywords input for additional papers  
* Paper URL input  
* PDF uploader  
* Additional textual material input  
* "Submit Additional Knowledge" button  
* "Next Step: Fine-grained Hypothesis Generation" button

**Operation:**

1. Review retrieved papers and textual materials  
2. Remove irrelevant items using the "Delete" buttons  
3. Add additional knowledge by:  
   * Entering keywords for paper retrieval  
   * Providing paper URLs  
   * Uploading PDF files  
   * Adding textual material  
4. Click "Submit Additional Knowledge" to process new inputs  
5. When satisfied with the knowledge base, click "Next Step: Fine-grained Hypothesis Generation"

**Expected Output:**  
 The system will display extracted knowledge from papers and textual materials, which will be used to inform the fine-grained hypothesis generation.

#### **3.1.4 Step 4: Fine-grained Hypothesis Generation**

**Purpose:**  
 Transform the high-level hypothesis into a detailed lattice structure with specific mechanical properties.

**Interface Elements:**

* Fine-grained hypothesis display with lattice properties  
* Chat interface for discussion with an AI assistant  
* Feedback text area  
* Additional lattice property dimensions input  
* "Submit Feedback" button  
* "Next Phase: 3D Structure Synthesis" button

**Operation:**

1. Review the generated fine-grained hypothesis and lattice properties  
2. Use the chat interface to discuss specific aspects with the AI assistant  
3. Provide feedback in the designated text area  
4. Specify additional lattice property dimensions if needed  
5. Click "Submit Feedback" to refine the hypothesis  
6. When satisfied, click "Next Phase: 3D Structure Synthesis"

**Expected Output:**  
 The system will display a detailed hypothesis in JSON format with specific lattice properties (Young's modulus, Shear modulus, Poisson's ratio). After refinement, you can proceed to Phase 2\.

### **3.2 Phase 2: 3D Structure Synthesis**

#### **3.2.1 Step 5: 3D Structure Generation**

**Purpose:**  
 Generate a 3D lattice structure based on the fine-grained hypothesis and its specified mechanical properties.

**Interface Elements:**

* Research question and hypothesis display  
* 3D structure visualization (GIF)  
* Target and actual lattice properties display  
* Property optimization selector  
* "Regenerate Structure" button  
* "Next Step: Structure Refinement" button

**Operation:**

1. Review the displayed 3D structure and its properties  
2. Compare target and actual lattice properties  
3. Select a specific lattice property from the dropdown list to optimize  
4. Click "Regenerate Structure" if you want to try generating a different structure  
5. When satisfied, click "Next Step: Structure Refinement"

**Expected Output:**  
 The system will display a 3D lattice structure and the corresponding calculated mechanical properties. You can then proceed to the refinement stage.

#### **3.2.2 Step 6: Structure Refinement**

**Purpose:**  
 Refine the generated lattice structure to optimize mechanical properties and ensure structural validity.

**Interface Elements:**

* Original vs. refined structure comparison (GIFs)  
* Property comparison display  
* Refinement explanation  
* Property re-optimization selector (sidebar)  
* "Refine Again" button (sidebar)

**Operation:**

1. Compare the original and refined structures visually  
2. Review the property changes in the comparison table  
3. Read the automatic refinement explanation  
4. If needed:  
   * Select another property to optimize in the sidebar  
   * Click "Refine Again" to perform another refinement cycle

**Expected Output:**  
 The system will display both the original and refined structures with their respective properties, along with an explanation of the improvements made during refinement.

## **4\. User Interface Reference**

### **4.1 Sidebar Elements**

**User Information:**

* Displays current username  
* Shows login status

**Model Selection:**

* Dropdown to select the backbone foundation model  
* Options include OpenAI-GPT and FT-LLM (fine-tuned for metamaterials)

**Interaction History:**

* Expandable section showing the history of all interactions  
* Displays research questions, hypotheses, feedback, and other key information from the session

**Optimization Controls (Stage 6):**

* Property selection dropdown for re-optimization  
* "Refine Again" button to initiate another refinement cycle

### **4.2 Main Interface Elements**

**Stage Headers:**

* Display current phase and step information  
* Include informational text about the current stage's purpose

**Text Input Areas:**

* Research question input: For entering the primary research question  
* Feedback input: For providing expert feedback on hypotheses  
* Additional material input: For adding textual reference material  
* Additional dimensions input: For specifying lattice property dimensions

**File Upload:**

* PDF uploader: For adding reference papers and documents

**URL Input:**

* Paper URL field: For adding references via publicly accessible URLs

**Selection Dropdowns:**

* Demo selector: For choosing preset demonstration scenarios  
* Preset content selectors: For selecting predefined feedback or materials in demo modes  
* Property optimization selector: For choosing which property to target during structure refinement

**Action Buttons:**

* "Generate Hypothesis": Initiates hypothesis generation  
* "Submit Feedback": Processes user feedback to refine hypotheses  
* "Next Step/Phase" buttons: Progress to subsequent stages  
* "Delete" buttons: Remove specific retrieved items  
* "Regenerate Structure": Creates a new 3D structure  
* "Refine Again": Initiates another structure refinement cycle

**Visualization Elements:**

* Hypothesis display: Shows generated and refined hypotheses  
* Property tables: Displays lattice mechanical properties  
* 3D structure visualization: Shows GIF animations of generated structures

### **4.3 Chat Interface**

**Chat Modal:**

* Expandable interface for discussion with AI assistant  
* Displays conversation history with clear user/assistant separation

**Message Input:**

* Text field for entering messages to the AI assistant  
* "Send" button to submit messages

**Message Display:**

* Color-coded message bubbles (blue for user, gray for assistant)  
* Markdown support for formatted text and code

**Special Features:**

* Typing indicator during response generation  
* Status updates during processing  
* Progress bars for long operations

## **5\. Demo Examples**

### **5.1 Demo 1: Weight-Supporting Lattice Structure**

**Scenario:**  
 Design of a 3D printed lattice structure for supporting weights with minimal material usage.

**Preset Content:**

* Research Question: "Let's design a 3D printed lattice structure for supporting weights. The weight is 10 kg and the lattice structure is about 5 cm in size. The material is polymer with modulus of 20 GPa and strength of 5 MPa. Please design a periodic lattice structure with minimum material usage."  
* Preset Feedback (Stage 2): "Please use the most efficient lattice structures, e.g., lattice structures that are known for high stiffness and strength."  
* Preset Papers: "Ultralight, Ultrastiff Mechanical Metamaterials"  
* Preset Feedback (Stage 4): "Octet lattice is a cubic material, there are constraints on its modulus and Poisson's ratio. For instance, the modulus in the x, y, and z directions should be the same. In addition, the strength of the lattice should be considered in finalizing the design, since we want the lattice to be safely supporting a weight."

**Running the Demo:**

1. Select "Weight-Supporting Lattice Structure" from the demo selector  
2. Click "Generate Hypothesis"  
3. Review the generated hypothesis (typically recommending octet-truss lattice structure)  
4. Select "Preset feedback" and "Preset paper link" if available  
5. Progress through each stage, observing how the system refines the design based on the physical constraints

**Key Features:**

* Demonstrates knowledge integration from referenced papers  
* Shows optimization for strength-to-weight ratio  
* Illustrates how the octet-truss structure is particularly effective for weight-bearing applications  
* Showcases property optimization focusing on Young's modulus  
* Highlights the importance of considering material constraints for cubic lattice structures

### **5.2 Demo 2: Robotics Fingertip Design**

**Scenario:**  
 Design of a lattice structure for a robotic fingertip that mimics human hand properties.

**Preset Content:**

* Research Question: "Our task is to design a lattice structure for the fingertip of a robotic hand with the size of a human hand. We need to determine what material, lattice unit cell, and volume fraction to use. Note that we want the lattice structure-based fingertip to have mechanical properties close to that of an actual human hand and is capable of having large deformation repeatedly. The designed lattice structure will be printed by a Formlab 3D printer."  
* Preset Feedback (Stage 2): "Secant modulus of the human fingertip is about 0.05 MPa."  
* Preset Papers: “Contact mechanics of the human finger pad under compressive loads”  
* Preset Feedback (Stage 4): "We want to use lattice types that have isotropic mechanical behavior. It should also provide efficient space-filling and uniform deformation characteristics."

**Running the Demo:**

1. Select "Robotics Fingertip Design" from the demo selector  
2. Click "Generate Hypothesis"  
3. Review the generated hypothesis (typically recommending compliant structures with biomimetic properties)  
4. Select "Preset feedback" and "Preset paper link" if available  
5. Progress through each stage, observing how the system designs a structure with mechanical properties similar to human tissue

**Key Features:**

* Focuses on biomimetic design principles  
* Demonstrates how to achieve soft tissue-like properties using lattice structures  
* Highlights isotropic mechanical behavior considerations  
* Showcases approaches for achieving repeatable large deformation capability  
* Incorporates 3D printer constraints (Formlab) into the design process

### **5.3 Demo 3: Alternative Robotics Fingertip Design**

**Scenario:**  
 An alternative approach to designing a lattice structure for a robotic fingertip with emphasis on modulus reduction techniques.

**Preset Content:**

* Research Question: "Our task is to design a lattice structure for the fingertip of a robotics hand with the size of a human hand. We need to determine what material, lattice unit cell, and volume fraction to use. Note that we want the lattice structure-based fingertip to have mechanical properties close to that of an actual human hand and is capable of having large deformation repeatedly. The designed lattice structure will be printed by a Formlab 3D printer."  
* Preset Feedback (Stage 2): "Try some potential approaches to reduce the modulus of the lattice. For example: kinked branches, inverted branches, stochastic features, etc. Try to apply those principles to the unit cell design."

**Running the Demo:**

1. Select the alternative "Robotics Fingertip Design" from the demo selector  
2. Click "Generate Hypothesis"  
3. Review the generated hypothesis and observe how the system incorporates specific structural modifications  
4. Select "Preset feedback" if available  
5. Progress through each stage, focusing on how different branch configurations can reduce the effective modulus

**Key Features:**

* Explores specialized techniques for modulus reduction (kinked branches, inverted branches, stochastic features)  
* Demonstrates alternative approaches to the same design challenge  
* Highlights the relationship between structural modifications and mechanical properties  
* Showcases unit cell design principles for compliant mechanisms

### **5.4 Demo 4: Energy Absorption Lattice**

**Scenario:**  
 Design of a lattice material optimized for energy absorption under compression and impact loading, with additional fire resistance requirements.

**Preset Content:**

* Research Question: "Design a lattice material for energy absorption under compression and impact loading"  
* Preset Feedback (Stage 2): Extensive requirements including fire resistance, thermal insulation, mechanical strength, safety, cost-effectiveness, maintainability, and durability. Includes specific application scenarios (wildland-urban interface fires, urban fires, industrial fires, high-rise building fires, rural fires) and standards to consider.

**Running the Demo:**

1. Select "Energy Absorption Lattice" from the demo selector  
2. Click "Generate Hypothesis"  
3. Review the generated hypothesis (typically recommending structures with controlled buckling or crushing mechanisms)  
4. Select "Preset feedback" if available  
5. Progress through each stage, observing how the system balances energy absorption with fire resistance requirements

**Key Features:**

* Focuses on the hypothesis generation capability instead of the 3D structure synthesis
* Demonstrates the capability of the model in proposing novel hypotheses that addresses complex real world application oriented problems with with multiple constraints
* Addresses the capability of the model in addressing multifunctional design requirements (mechanical, thermal, safety) 
* Demonstrates compliance with industry standards for fire resistance  
* Highlights the relationship between structural design and energy dissipation mechanisms  
* Showcases considerations for different failure modes under thermal and mechanical loading  
* Incorporates sustainability and environmental factors into material selection