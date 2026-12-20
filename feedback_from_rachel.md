Hi Caterina, thanks for sharing your project!

What I like: your code finds the MRI files automatically with glob and sorts them by their names, so no file paths are typed by hand. Your histogram is nicely customised too.

What could be improved: the notebook has few explanations. It would benefit from comments that explain why you chose certain lines of code or settings, such as your cut coordinations in your brain map.
All the comments are in Italian. Please translate this so it is easier to follow.
You could be more specific when it comes to the x-axis and y-axis titles (e.g. stating z-scores in your x-axis of your histogram.

Small extra tip: nibabel and matplotlib are imported in the histogram cell (and matplotlib twice). Moving all imports to the first code cell would keep the notebook tidier.
