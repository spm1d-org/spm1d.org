

.. _sphx_glr_gallery_nonparametric:

Nonparametric inference
-----------------------




.. raw:: html

  <div id='sg-tag-list' class='sphx-glr-tag-list'></div>


.. raw:: html

    <div class="sphx-glr-thumbnails">

.. thumbnail-parent-div-open

.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="Permutation inference is a nonparametric method that does not assume normality and which uses observation label permutation to calculate critical thresholds and other probabilistic quantities numerically (and thus slowly) directly from the data. It iteratively relabels the observations in ways that are equivalent under the null hypothesis, recalculates the test statistic for each relabeling, stores the maximum test statistic (z-max) for each relabeling and then calculates the critical threshold from the resulting z-max distribution simply as a distribution percentile. This procedure is equivalent to the &quot;Fmax&quot; procedure from the functional data literature.">

.. only:: html

  .. image:: /gallery/nonparametric/images/thumb/sphx_glr_permutation_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/nonparametric/images/thumb/sphx_glr_permutation_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/nonparametric/permutation`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">Permutation inference</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="Answer: In most cases the default number of permutations is appropriate. By default spm1d uses all possible permutations when there are 10,000 or fewer and 10,000 randomly selected permutations otherwise. Fewer permutations (e.g., nperm=1000) execute faster and can be used for preliminary analyses. Final results should generally use at least 10,000 permutations or all possible permutations (``nperm=-1``). More generally, it is good practice to vary both nperm and the random number generator state via np.random.seed and to examine the numerical stability of the results. If changes to nperm and np.random.seed do not qualitatively affect results then the results may be regarded as sufficiently stable.">

.. only:: html

  .. image:: /gallery/nonparametric/images/thumb/sphx_glr_nperm_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/nonparametric/images/thumb/sphx_glr_nperm_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/nonparametric/nperm`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">How many permutations?</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="General recipe: Use random field theory (RFT) inference as the default and use permutation inference to check the RFT results. If the two methods yield qualitatively similar results, it may generally be concluded that RFT&#x27;s normality assumption did not affect the conclusions. If they differ qualitatively, first check the data for potential sources of non-normality (e.g., outliers) and fix any data problems that exist. Permutation inference is not automatically the safer choice because several numerical problems may compromise its accuracy, for example: small samples and unequal group variances. For these situations parametric (RFT) inference usually performs better (see permutation).">

.. only:: html

  .. image:: /gallery/nonparametric/images/thumb/sphx_glr_nonnormal_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/nonparametric/images/thumb/sphx_glr_nonnormal_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/nonparametric/nonnormal`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">When to use nonparametric inference</div>
    </div>


.. raw:: html

    <div class="sphx-glr-thumbcontainer" tooltip="Permutation inference can be applied to registered 2D data by flattening each image into a 1D array. The critical threshold zc is valid for 2D data because it depends only on the distribution of the image maximum, and not on the spatial structure of the domain. Cluster p-values can not be calculated using spm1d because 2D cluster assessment requires 2D data processing procedures that are excluded from spm1d.">

.. only:: html

  .. image:: /gallery/nonparametric/images/thumb/sphx_glr_data2d_thumb.png
    :alt:
    :class: only-light

  .. image:: /gallery/nonparametric/images/thumb/sphx_glr_data2d_thumb_dark.png
    :alt:
    :class: only-dark

  :doc:`/gallery/nonparametric/data2d`

.. raw:: html

      <div class="sphx-glr-thumbnail-title">2D data</div>
    </div>


.. thumbnail-parent-div-close

.. raw:: html

    </div>


.. toctree::
   :hidden:

   /gallery/nonparametric/permutation
   /gallery/nonparametric/nperm
   /gallery/nonparametric/nonnormal
   /gallery/nonparametric/data2d

