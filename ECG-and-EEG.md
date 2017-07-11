Convolutional neural networks (CNN) were chosen as the
target method firstly because, they require minimal data preprocessing
and are exceptionally good at signal recognition,
often close to or even better than humans. The second reason
for CNN application is the task itself: majority of heart
problems today are diagnosed by doctors who look directly at
the ECG for visual clues, therefore the task is based on detection
of abnormalities in input data. Third, symbol processing,
the basis of classical machine learning paradigm, is not best
suited for ECG recognition tasks since the shape differences
are hard to symbolically represent and are quite sensible to
noise.
CNN can avoid the problems mentioned above since it
learns multiple feature maps (filters) in each layer of the network
and abstracts the whole image into a meaningful conclusion.
An example would be the first layer that can recognize
one peak shape in the signal with succeeding layers of
the network a peak and two valleys from the QRS. This way,
noise and other obstacles can be successfully eliminated in
detecting complex forms, e.g. QRS complexes and the three
common heart problems.

**arrhythmias algorithm**

References:
http://www.ijcai-boom.org/uploads/5/1/6/8/51680821/deep_learning_for_diagnosing_heart_problems_from_ecg_signals.pdf
