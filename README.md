# Chagas Explorer

## Run the app

Extract the ZIP and open `index.html` in a modern browser. All code, illustrations, typefaces and the 3D renderer are embedded. The app works offline. The links in Sources open the published references online.

## Present the journey

1. Select **Journey**, enter fullscreen and press Play. The animation lasts 45 seconds. Adjust the speed, drag the time slider or choose a stage to pause there. Press Play to continue.
2. Use **Inspect bug in 3D** to rotate the triatomine by dragging. The wheel or the plus and minus buttons change the magnification.
3. Select **2D pathway** for all five stages. Select any panel to return to that part of the journey.
4. In **House model**, switch on **Compare with c = 0** to compare forest migration with a scenario without it. Point at the graph to read the estimated number of houses in each state. Select **Reset** to restore the defaults.
5. Choose **Export** to save the current scene, the full pathway or the graph as a PNG. The CSV contains time, S, I, R and the chosen parameters. When the comparison is on, it also contains the c = 0 curves.

## Put the app on GitHub Pages

1. Use a repository intended for this project. Commit the extracted `index.html` to the root of the publishing branch, typically `main`. Only this file is needed.
2. Open the repository's **Settings** and select **Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose the branch containing the file, select **/(root)** and save. When the deployment is ready, open the site link in Pages. Publishing on GitHub Pages normally makes the site publicly accessible.

[GitHub Pages setup instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Explain the science

The forest-to-house scene illustrates the process represented by cS. Infestation from other houses contributes βIS. The paper counts a house in I once a viable colony is present. Treatment moves houses to R, and loss of protection returns them to S.

The later scenes illustrate a separate biological process. An infected triatomine can deposit feces containing *Trypanosoma cruzi* near a bite. Rubbing contaminated material into broken skin can allow entry. The journey illustrates a possibility. The paper's equations do not predict infection in an individual.

The simulation uses the rates from Table 1 and starts with S = 45, I = 5 and R = 0. The default fractional order is 0.90. At model time 20, the default solution gives approximately 5.31 susceptible, 8.29 infested and 36.40 treated houses. Fractional values arise because the model represents continuous quantities. The animation clock, distances and magnifications are illustrative.

## Sources

- Iyiola, Olaniyi, Bismark Oduro and Lanre Akinyemi. [Analysis and solutions of generalized Chagas vectors re-infestation model of fractional order type](https://doi.org/10.1016/j.chaos.2021.110797). *Chaos, Solitons & Fractals*, vol. 145, 2021, article 110797. See Figure 2, equations (4)–(7) and Table 1.
- Centers for Disease Control and Prevention. [How Chagas Disease Spreads](https://www.cdc.gov/chagas/spreads/index.html).
- World Health Organization. [Chagas disease questions and answers](https://www.who.int/news-room/questions-and-answers/item/chagas-disease).

The forest and bedroom are AI-generated illustrations. The animated insect and skin cross-section are schematic. Third-party licenses for Three.js, Manrope and Source Serif 4 are included in the HTML.
