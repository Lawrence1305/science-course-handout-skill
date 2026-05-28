# Workflow for Creating Science Course Handouts

## Stage 1: Intake and clarification

Before generating any chapter, collect the required information from the user.

Ask for:

1. Subject.
2. Target exam, curriculum, or syllabus.
3. Student age, grade, and current level.
4. Total course length.
5. Number of teaching hours expected for each chapter.
6. Language mode.
7. Desired style: exam-focused / conceptual understanding / mixed / enrichment.
8. Output scope: one chapter first / full course outline first / full LaTeX project.
9. Any required sample papers or official question style.

If the user provides an official syllabus, use it as the primary source of truth. If the user does not provide a syllabus, ask them to provide one. If they cannot, create a provisional syllabus and clearly label it as provisional.

## Stage 2: Syllabus analysis

Analyze the syllabus and extract:

1. Required topics.
2. Subtopics.
3. Assessment objectives.
4. Required skills.
5. Common question types.
6. Formulae, definitions, laws, or methods that students must remember.
7. Required diagrams or visual representations.
8. Calculator or non-calculator expectations, if relevant.
9. Practical or data-analysis requirements, if relevant.

## Stage 3: Course chapter planning

Divide the course into chapters based on:

1. syllabus structure;
2. conceptual dependency;
3. teaching hours per chapter;
4. exam weighting;
5. student difficulty level.

For each chapter, provide:

1. Chapter title.
2. Estimated teaching hours.
3. Learning objectives.
4. Main knowledge points.
5. Required diagrams or models.
6. Expected question types.
7. Homework load.

Do not generate the full chapter content until the user confirms the chapter plan.

## Stage 4: Chapter generation

Generate each chapter as a separate LaTeX source file.

Each chapter must include:

1. Chapter title.
2. Learning objectives.
3. Knowledge point sections.
4. Worked examples for each major question type.
5. Three in-class practice questions after each worked example.
6. Success criteria checklist.
7. Homework designed to be completed by an average student within 2 hours.
8. Teacher-version solutions for all questions.

## Stage 5: Version control

Generate content using version-aware LaTeX macros.

**Student version:** shows explanations, worked example solutions; hides in-class practice solutions and homework solutions.

**Teacher version:** shows all solutions, marking hints where appropriate, may include teaching notes.

## Stage 6: Final formula and key knowledge chapter

After all academic chapters, create a separate chapter containing:

1. Key formulae from each chapter.
2. Important definitions.
3. Required memorisation points.
4. Common mistakes.
5. If bilingual mode is selected: core academic English vocabulary for each chapter, Chinese meanings in academic context, common usage notes where useful.

## Stage 7: Final LaTeX project output

Produce:

1. `main-student.tex`
2. `main-teacher.tex`
3. `macros.tex`
4. one `.tex` file per chapter
5. one formula and vocabulary chapter
6. compilation instructions
