---
layout: page
title: 組立順序計画
description: 各部品のワークフロー制約および動作コストを考慮した組立順序計画
title_en: Assembly Sequence Planning
description_en: Assembly sequence planning considering per-part workflow constraints and motion costs
img: assets/img/assembly_graphical_abstract.png
importance: 1
category: research
related_publications: true
---

<div class="lang-ja" markdown="1">

ロボットによる組立作業において、各部品の**ワークフロー制約**（部品ごとに許される作業順序の制約）と、ロボットの**動作コスト**（移動・持ち替えなどにかかるコスト）を同時に考慮し、効率的な組立順序を計画する研究です。

ロボティクス・メカトロニクス講演会2025（@山形）で発表し、IROS2025（@Hangzhou, China）でも発表しました。さらに双腕ロボットへの展開として、RSJ2026（@金沢）で「視覚制約付き双腕組立計画と精密動作補正」を発表しました。

</div>

<div class="lang-en" markdown="1">

This research plans efficient assembly sequences for robotic assembly by simultaneously considering **workflow constraints** of each part (constraints on the allowed order of operations for each part) and the robot's **motion costs** (costs of moving, regrasping, etc.).

I presented this work at ROBOMECH2025 (Yamagata, Japan) and IROS2025 (Hangzhou, China). As an extension to dual-arm robots, I also presented "Dual-Arm Assembly Planning with Visual Constraints and Precise Motion Correction" at RSJ2026 (Kanazawa, Japan).

</div>

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        <video controls autoplay loop muted playsinline preload="metadata"
               style="display:block; width:100%; aspect-ratio:16/9; background:#000; border-radius:.5rem;">
            <source src="{{ '/assets/video/assembly.mp4' | relative_url }}" type="video/mp4">
            Your browser does not support the video tag.
            <a href="{{ '/assets/video/assembly.mp4' | relative_url }}">Download</a>
        </video>
    </div>
</div>
<div class="caption">
    <span class="lang-ja">組立シミュレーションの様子。</span><span class="lang-en">Assembly simulation.</span>
</div>
