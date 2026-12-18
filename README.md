<h1 align="center">
  <img src="assets/wordmark.svg" width="280" alt="MetHoR"><br>
  Metric Hand Motion Reconstruction from Egocentric Videos
</h1>

<p align="center">
  <a href="https://yeezie6.github.io/">Yiqing Wang</a><sup>1,2</sup> ·
  Congsheng Xu<sup>1,2</sup> ·
  Dongping Chen<sup>2</sup> ·
  Yi Yang<sup>1,2</sup> ·
  Ziheng Xi<sup>2</sup> ·
  Xiangcheng Liu<sup>2</sup> ·
  Wei Xiao<sup>2</sup> ·
  Mingzhe Ye<sup>1,2</sup><br>
  Wenchao Yue<sup>2</sup> ·
  Qi Zhang<sup>2</sup> ·
  Zhisheng Zheng<sup>2</sup> ·
  Haonan Wang<sup>2</sup> ·
  Xiaokang Yang<sup>1</sup> ·
  Zhijie Deng<sup>1</sup> ·
  Yao Mu<sup>1</sup>
</p>

<p align="center"><sup>1</sup> Shanghai Jiao Tong University &nbsp;·&nbsp; <sup>2</sup> Sharpa Robotics</p>

<p align="center">
  <strong><a href="https://yeezie6.github.io/methor/">Project page</a></strong> &nbsp;·&nbsp;
  <strong><a href="https://arxiv.org/abs/2612.28413">arXiv</a></strong> &nbsp;·&nbsp;
  <strong><a href="https://yeezie6.github.io/methor/#film">▶ Watch the research film</a></strong>
</p>

<p align="center">
  <a href="https://yeezie6.github.io/methor/#film"><img src="assets/teaser-poster.webp" width="960" alt="Watch the MetHoR research film. The poster shows reconstructed hands performing everyday actions in first-person video."></a>
</p>

MetHoR reconstructs 3D hand motion in metric world coordinates, even as hands cross the image boundary or briefly leave the camera’s view.

## Method

- **TwinBox** pairs two crops of the same partially visible hand with one complete 3D target, reducing the effect of crop changes on estimated wrist depth.
- **CaliFlow** learns from trajectories with visibility-dependent errors and dropouts to refine poses and fill gaps in world space.

With ground-truth boxes, MetHoR achieves the lowest wrist translation error on five benchmarks. On ground-truth right-hand tracks from unseen H2O sequences, it reduces world-space joint error by **58%** compared with HaWoR, to **15.7 mm**.

## Code and weights

We will release part of the code and selected model weights soon.

## Citation

```bibtex
@misc{wang2026methor,
  title         = {{MetHoR}: Metric Hand Motion Reconstruction from Egocentric Videos},
  author        = {Wang, Yiqing and Xu, Congsheng and Chen, Dongping and
                   Yang, Yi and Xi, Ziheng and Liu, Xiangcheng and Xiao, Wei and
                   Ye, Mingzhe and Yue, Wenchao and Zhang, Qi and Zheng, Zhisheng and
                   Wang, Haonan and Yang, Xiaokang and Deng, Zhijie and Mu, Yao},
  year          = {2026},
  eprint        = {2612.28413},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.28413}
}
```
