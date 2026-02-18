## TADM (2024) by Litrica

_Litrico, M., Guarnera, F., Giuffrida, M. V., Ravi, D., & Battiato, S. (2024). TADM: Temporally-Aware Diffusion Model for Neurodegenerative Progression on Brain MRI. In International Conference on Medical Image Computing and Computer-Assisted Intervention (MICCAI) (pp. 444-453). Springer Nature Switzerland_

- Predictive Modeling: The researchers developed a model that generates future brain MRI scans to help clinicians visualize how neurodegenerative diseases progress in individual patients.

- Time-Aware Learning: Instead of predicting a full image from scratch, the model learns the specific intensity changes (differences) that occur between scans over a certain time interval.

- Age Gap Focus: By conditioning the model on the "age gap" rather than just the patient's age, it better understands the relationship between structural brain changes and the time elapsed.

- Enhanced Accuracy: The system uses a "Brain-Age Estimator" during training to ensure the generated images look like the brain of someone at the correct age.

- Proven Performance: Tests on the OASIS-3 dataset showed significant improvements over previous methods, reducing errors in measuring brain region sizes by an average of 24%.

## 