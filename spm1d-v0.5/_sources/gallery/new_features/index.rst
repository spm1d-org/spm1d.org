

.. _sphx_glr_gallery_new_features:

New in 0.5
----------



.. raw:: html

  <div id='sg-tag-list' class='sphx-glr-tag-list'></div>


.. raw:: html

    <div class="sphx-glr-thumbnails">

.. thumbnail-parent-div-open

.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="spm1d v0.4 assumed equal variances and sphericity for most ANOVA procedures. Version 0.5 implements these corrections for most ANOVA procedures, where neither equal variance nor sphericity is assumed by default. ℹ️">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_covariance_models_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_covariance_models_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/covariance_models`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">n-way RM-ANOVA with corrections</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="ANCOVA was unavailable in spm1d version 0.4 but appears in 0.5 as: spm1d.stats.ancova( y, A, x ) where the group effect A is adjusted according to the continuous covariate x.">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_ancova_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_ancova_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/ancova`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">ANCOVA</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="In spm1d v0.4 only manova1 (one-way MANOVA) was available.  Version 0.5 adds manova2, manova3 and mancova. The 0.5 implementation of MANCOVA permits one factor with any number of covariates. Wilks&#x27; Λ is used in all tests with test statistic: Rao&#x27;s F.">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_manova_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_manova_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/manova`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">n-way MANOVA and MANCOVA</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="In spm1d v0.4 cluster plotting was supported only as highlighting suprathreshold areas for a test statistic continuum. Version 0.5 adds two new functions that allow you to superimpose cluster results on  arbitrary axes:">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_cluster_plots_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_cluster_plots_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/cluster_plots`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Cluster plot options</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="spm1d 0.5 supports R-style formulas:">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_formulas_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_formulas_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/formulas`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Formulas</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="In spm1d 0.4 post hoc comparisons were unsupported. In version 0.5 a new posthoc method has been implemented to facilitate post hoc testing for relevant univariate and multivariate procedures.">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_posthoc_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_posthoc_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/posthoc`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Post hoc tests</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="spm1d version 0.5 introduces an effect_size method that returns effect-size continua. The returned effect size type depends on the test type:">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_effect_size_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_effect_size_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/effect_size`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Effect sizes</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="Version 0.5 introduces a p_zmax attribute that stores the p-value associated with the maximum test statistic value. This p-value is available regardless of whether the null hypothesis is rejected. A non-significant result can therefore be reported as &quot;failed to reach significance (p = 0.116)&quot;. However, note that p-value accuracy decreases as the p-value increases, and that p-values greater than 0.5 are generally inaccurate.">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_p_zmax_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_p_zmax_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/p_zmax`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">p-values for non-significant results</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="spm1d 0.5 offers five inference methods, three more than 0.4.  The desired inference method can be selected using the method argument of inference:">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_inference_methods_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_inference_methods_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/inference_methods`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Inference methods</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="spm1d introduces test_normality as a method of test statistic objects. This method applies the D&#x27;Agostino–Pearson K² test to the model&#x27;s residuals for all univariate spm1d.stats tests. For 1D data the K² field is thresholded using random field theory.">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_normality_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_normality_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/normality`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Normality tests</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="spm1d version 0.5 introduces a test_sphericity method that conducts Mauchly&#x27;s sphericity test for repeated-measures designs.">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_sphericity_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_sphericity_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/sphericity`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Sphericity test</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="spm1d 0.5 supports one- and two-tailed tests via the dirn keyword argument:">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_directional_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_directional_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/directional`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Directional hypotheses</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="spm1d 0.5 supports ROI specification at the inference stage via inference( alpha, roi=roi ). ROI analysis is available for all spm1d.stats procedures including multivariate tests.">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_roi_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_roi_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/roi`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Regions of interest</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="spm1d 0.5 introduces a random number generator module: spm1d.rng to  generate random 0D and 1D datasets for most procedures in spm1d.stats. Means, variances, smoothness and non-sphericity can all be specified.">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_rng_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_rng_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/rng`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Random datasets for any design</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="spm1d 0.5 introduces results saving and loading in HDF5 format via spm1d.io.save and spm1d.io.load. In version 0.4 saving was possible only through custom pickling, but as of v0.5 saving and loading are officially supported. Results may be saved before or after inference. The saved files can be easily read in MATLAB, R and any other language that supports HDF5.">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_saving_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_saving_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/saving`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Saving and loading results</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="spm1d 0.5 uses an improved smoothness measure for multivariate data. Version 0.4 simply averaged smoothness estimates across components but this neglects the smoothness of local vector changes. spm1d 0.5 uses the multivariate Lipschitz–Killing curvature (LKC) estimator of Taylor &amp; Worsley (2008).">

.. only:: html

  .. image:: /gallery/new_features/images/thumb/sphx_glr_mv_smoothness_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/new_features/images/thumb/sphx_glr_mv_smoothness_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/new_features/mv_smoothness`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Multivariate data smoothness estimates</div>
    </div>


.. thumbnail-parent-div-close

.. raw:: html

    </div>


.. toctree::
   :hidden:

   /gallery/new_features/covariance_models
   /gallery/new_features/ancova
   /gallery/new_features/manova
   /gallery/new_features/cluster_plots
   /gallery/new_features/formulas
   /gallery/new_features/posthoc
   /gallery/new_features/effect_size
   /gallery/new_features/p_zmax
   /gallery/new_features/inference_methods
   /gallery/new_features/normality
   /gallery/new_features/sphericity
   /gallery/new_features/directional
   /gallery/new_features/roi
   /gallery/new_features/rng
   /gallery/new_features/saving
   /gallery/new_features/mv_smoothness

