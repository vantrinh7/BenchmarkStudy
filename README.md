# Benchmark Study

At the present, this study investigates the cooperative binding of oxygen to hemoglobin, focusing on the application of the Hill and Adair equations to modeling oxygen-hemoglobin interactions. Protein-ligand binding is a foundational concept in biochemistry with critical implications for human physiology. Deepening our understanding of these oxygen binding mechanisms supports the advancement of biomedical applications and therapeutic interventions for respiratory and cardiovascular diseases.

## Difficulty breakdown
This sample task is difficult for multiple reasons. <br>
* **Advanced biochemical concepts and areas of active research**: Topics requiring not just advanced knowledge but also research skills can stump models. <br>
* **Easily confused mathematical notations**: There are multiple versions of the equation used in the task (resulting from extensive studies in the field). The model needs to select the correct version among very closely related and easily confused versions. <br> 
* **Multi-step problem solving**: Solving problems that require multiple steps to reach the conclusion is a way to stump the models. The models may oversimplify the problem, remove necessary steps, and reach a wrong conclusion.  <br>
* **Interpreting and transforming graphs**: This task requires the interpretation of a biphasic graph, which is uncommon and rather difficult to comprehend. Transforming axes and generating a completely new graph to solve the problem adds another layer of difficulty, as models can struggle to come up with graph generation as a step to solving the problem. <br>
* **Potential for examining many related difficult questions and capabilities**:
  * Example additional questions: using data from different hemoglobin mutations, evaluating the transition of hemoglobin from low affinity to high affinity state, and examining allosteric effectors.
  * Example additional capabilities to be tested: converting between challenging graphs (such as between sigmoidal and biphasic graphs), evaluating datasets from an aggregate of different experimental techniques, and deriving new equations from existing equations.

## Expertise
My expertise is provided in the following. <br>
* **Basic science knowledge**: With a background in molecular biochemistry, I can provide expertise in questions that command the use of textbook biochemistry knowledge. <br>
* **Research-backed judgement**: I have multiple years of research, wet lab work, and co-authored publications. I can synthesize scientific studies and provide judgement backed by peer-reviewed studies. <br>
* **Teaching experience**: With previous experience in teaching, I can identify knowledge gaps and provide guidance on filling those gaps.
* **Model training experience**: I have previous experience in training frontier models in tasks such as creating prompts, evaluating side-by-side, ranking outputs, code debugging, and evaluating STEM queries. I can recognize the struggles of a model. <br>

## File Description
* **Sample task and solution**: This file contains a sample task and the solution. The task requires comprehending a biphasic oxygen hemoglobin binding curve, transforming linear axes to log axes, applying the correct form of the Hill equation, and calculating the final values of the partial pressures of oxygen at half saturation for hemoglobin and myoglobin. <br>

* **Oxygen-hemoglobin binding data**: The first sheet contains the raw data points of partial pressure of oxygen pO<sub>2</sub> and oxygen saturation Y/(1-Y) for wild-type hemoglobin (Hb), myoglobin (Mb), recombinant hemoglobin (rHb), and hemoglobin treated with inositol hexaphosphate. The second sheet contains a plot of pO<sub>2</sub> versus Y/(1-Y) with each data point labeled with exact x and y coordinates. The third sheet contains plots before and after the transformation of linear axes into logarithmic axes. <br>
  
* **Analysis of responses from current frontier models (Claude, ChatGPT, Gemini)**: This file contains the responses from Claude Sonnet 5.5., GPT 6, and Gemini 3.8 Flash when presented with the task and an analysis of the responses. 

* **Additional tasks (ubiquitinstructure.ipynb)**: This is a preview to a task evaluating the conjugation of ubiquitin to denatured hemoglobin. The following image was generated from the Jupyter Notebook file and shows the molecular structure of ubiquitin and several red bubbles as atoms of interest.


<img src="structure.gif" width="400">
