<h1 align="center">Sem-IOGA</h1>

<p align="center">
  <strong>An Indoor-Outdoor Ground-Aerial Semantic LiDAR Dataset for Cooperative SLAM</strong>
</p>

> [!NOTE]
> **Release status** — Sem-IOGA will be publicly available after our paper receives final acceptance. Download links and usage instructions will be available here.

## Dataset at a Glance

**Sem-IOGA** supports research on cooperative simultaneous localization and mapping (CSLAM) with ground and aerial robots. It covers an outdoor campus, an underground parking facility, and routes connecting the two.

| Sequences | Total trajectory length | Annotated LiDAR frames | Semantic classes |
| :---: | :---: | :---: | :---: |
| **19** | **10.67 km** | **91,068** | **15** |

<p align="center">
  <img src="doc/overview.png" width="100%" alt="Sem-IOGA overview showing indoor and outdoor routes, robot sensor configurations, semantic point clouds, and ground-truth estimation">
</p>

## Ground and Aerial Observations

We recorded overlapping routes in separate sessions using one unmanned ground vehicle (UGV) and two unmanned aerial vehicles (UAVs). These overlaps support the evaluation of **ground–ground**, **aerial–aerial**, and **ground–aerial** loop closures across different viewpoints.

- **Sensors** — The UGV carries a Hesai XT-32 LiDAR, and each UAV carries a Livox Mid-360 LiDAR. The dataset also includes IMU measurements and approximately 120,000 camera images.
- **Semantic annotations** — Ground and aerial scans share the same 15 semantic classes, with a label for each LiDAR point.
- **Ground truth** — We optimized each trajectory against a surveyed prior map to obtain reference trajectories in a common coordinate frame.
