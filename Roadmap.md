## Relevant Literature

### League Publications

1. L. Contreras, Y. Matsusaka, T. Yamamoto, and H. Okada, "sDSPL - Towards a benchmark for general-purpose task evaluation in domestic service robots," TechRxiv preprint, 2021. [[url]](https://doi.org/10.36227/techrxiv.16689493.v1)
1. M. Matamoros, V. Seib and D. Paulus, "Trends, Challenges and Adopted Strategies in RoboCup@Home," in *IEEE International Conference on Autonomous Robot Systems and Competitions (ICARSC)*, 2019, pp. 1-6. [[url]](https://ieeexplore.ieee.org/document/8733622)
1. N. Massouh, L. Brigato, and L. Iocchi, "RoboCup@Home-Objects: Benchmarking Object Recognition for Home Robots," in *oboCup 2019: Robot World Cup XXIII*, pp. 397-407. [[url]](https://link.springer.com/chapter/10.1007/978-3-030-35699-6_31)
1. M. Matamoros, V. Seib, R. Memmesheimer and D. Paulus, "RoboCup@Home: Summarizing achievements in over eleven years of competition," in *IEEE International Conference on Autonomous Robot Systems and Competitions (ICARSC)*, 2018, pp. 186-191. [[url]](https://ieeexplore.ieee.org/document/8374181)
1. M. Matamoros, K. Harbusch, and D. Paulus "From Commands to Goal-Based Dialogs: A Roadmap to Achieve Natural Language Interaction in RoboCup@Home," in *RoboCup 2018: Robot World Cup XXII*, pp. 217-229. [[url]](https://link.springer.com/chapter/10.1007/978-3-030-27544-0_18)
1. L. Iocchi, D. Holz, J. Ruiz-del-Solar, K. Sugiura and T. van der Zant, "RoboCup@Home: Analysis and results of evolving competitions for domestic and service robots," *Artificial Intelligence*, vol. 229, 2015, pp. 258-281. [[url]](https://www.sciencedirect.com/science/article/pii/S0004370215001174)
1. D. Holz, L. Iocchi, and T. van der Zant, "Benchmarking intelligent service robots through scientific competitions: The RoboCup@ Home approach," in *AAAI Spring Symposium Series*, 2013. [[url]](https://www.aaai.org/ocs/index.php/SSS/SSS13/paper/viewPaper/5747)
1. T. Wisspeintner, T. van der Zant, L. Iocchi, and S. Schiffer, "RoboCup@ Home: Scientific competition and benchmarking for domestic service robots," *Interaction Studies*, vol. 10, no. 3, 2009, pp. 392-426. [[url]](http://www.diag.uniroma1.it/~iocchi/publications/AtHome-IS09.pdf)

### Related Articles and Survey Papers

1. I. Lee, "Service Robots: A Systematic Literature Review", *Electronics*, vol. 10, no. 21, e2658, 2021. [[url]](https://www.mdpi.com/2079-9292/10/21/2658)
    * Discusses some important challenges for service robots in general, in particular ethics, privacy, safety and security (similar to Zachiotis et al.)
1. S. Srivastava et al., "BEHAVIOR: Benchmark for Everyday Household Activities in Virtual, Interactive, and Ecological Environments," in *Conference on Robot Learning (CoRL)*, 2021. [[url]](https://arxiv.org/abs/2108.03332)
1. M. Basiri, E. Piazza, M. Matteucci, and P. Lima, "Benchmarking Functionalities of Domestic Service Robots Through Scientific Competitions," *KI-Künstliche Intelligenz*, vol. 33, no. 4, pp. 357-367, 2019. [[url]](https://link.springer.com/article/10.1007/s13218-019-00619-9)
    * Presents the evaluation approach used in the European Robotics League, which is split between functionality benchmarks (controlled tests of individual functionalities, such as object detection) and task benchmarks (directly comparable to our @Home tasks)
1. H. Li, S. Milani, V. Krishnamoorthy, M. Lewis, and K. Sycara, "Perceptions of Domestic Robots' Normative Behavior Across Cultures," in *Proceedings of the 2019 AAAI/ACM Conference on AI, Ethics, and Society*, pp. 345-351, Jan. 2019. [[url]](https://dl.acm.org/doi/10.1145/3306618.3314251)
    * Investigates the importance of a domestic robot's adaptation based on context and cultural norms
1. G. A. Zachiotis, G. Andrikopoulos, R. Gornez, K. Nakamura, and G. Nikolakopoulos, "A Survey on the Application Trends of Home Service Robotics," in *Proceedings of the IEEE International Conference on Robotics and Biomimetics (ROBIO)*, pp. 1999-2006, 2018. [[url]](https://ieeexplore.ieee.org/document/8665127)
    * Discusses different application areas for service robots. Lists some relevant challenges at the end (reliability, security, ethics, acceptability)
1. F. Amigoni, M. Luperto, and V. Schiaffonati, "Toward generalization of experimental results for autonomous robots," *Robotics and Autonomous Systems*, vol. 90, 2017, pp. 4-14. [[url]](https://www.sciencedirect.com/science/article/abs/pii/S0921889016305000)
1. T. S. Tadele, T. de Vries, and S. Stramigioli, "The Safety of Domestic Robotics: A Survey of Various Safety-Related Publications," *IEEE Robotics & Automation Magazine*, vol. 21, no. 3, 2014, pp. 134-142. [[url]](https://ieeexplore.ieee.org/document/6880806)
1. I. Leite, C. Martinho, and A. Paiva, "Social Robots for Long-Term Interaction: A Survey", *International Journal of Social Robotics*, vol. 5, 2013, pp. 291-308. [[url]](https://link.springer.com/article/10.1007/s12369-013-0178-y)
1. M. J. Islam, J. Hong and J. Sattar, "Person Following by Autonomous Robots: A Categorical Overview", *International Journal of Robotics Research*, vol. 38, issue 14, 2019. [[url]](https://journals.sagepub.com/doi/10.1177/0278364919881683)

## Domestic Robot Functionalities

A useful domestic service robot needs to be equipped with a wide variety of functionalities and fulfill various usability criteria. This section makes an attempt at summarising such functionalities and criteria so that (a) our competition tasks can cover as many of those as possible and (b) the extent to which they are covered in the competition is proportional to their relevance for the community. For each functionality, we assign:
* a qualitative `importance` score between 1 and 5 according to the following scale:
```
1. might be good to have, but not universally important
2. good to have, but only somewhat important
3. somewhere in between; no clear agreement can be reached
4. quite important, would significantly increase the robot's usefulness
5. essential functionality
```
* a qualitative `difficulty` score on a scale between 1 and 5 based on the current state of (a) research solutions for the problem and (b) software solutions - this score is thus supposed to be regularly updated according to advances in the state of the art:
```
1. generally solved research problem for which open-source software solutions are readily available
2. generally solved problem from a research perspective, but software solutions are lacking
3. somewhere in between; no clear agreement can be reached
4. various aspects of the problem have been addressed by the community, but various open challenges remain
5. a generally open research problem
```

The score assignment is done jointly by the TC. The product of the importance and difficulty scores is used to calculate a competition `relevance` score, the idea being that the more important and difficult a functionality is, the more relevant it is to cover it in the competition.

The list of functionalities and their scores is compiled based on:
* relevant publications about service robots in general and domestic robots in particular - both from the league and from the broader research community
* answers to a survey that was sent to the robotics community at the end of 2021 (the survey results are given [here](https://github.com/RoboCupAtHome/RuleBook/wiki/2021_CommunitySurveyResults))
* an [initial list of functionalities](https://docs.google.com/document/d/1-QNMROnmVhEll8ZL-iTbqeeAhRjrcUbbdLcupx_hC2U/edit) that was collected by previous TC members in the context of [this related issue](https://github.com/RoboCupAtHome/RuleBook/issues/675)

<table>
    <tr>
        <th style="text-align:center">Domain</th>
        <th style="text-align:center">Functionalities</th>
        <th style="text-align:center">Importance (<i>i</i>)<br/>(1-5)</th>
        <th style="text-align:center">Difficulty (<i>d</i>)<br/>(1-5)</th>
        <th style="text-align:center">Relevance  (<i>r</i>)<br /><i>i</i>*<i>d</i></th>
    </tr>
    <tr>
        <td>Navigation</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Manipulation</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Perception</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>World modelling</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Cognition</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Human-robot interaction</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Reliability and safety</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Security</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Ethics</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
</table>
