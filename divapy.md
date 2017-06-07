_class_ divapy.[**Diva**](https://github.com/yumilceh/divapy/blob/master/divapy.py#L36)()

## Methods
* [**get_audsom**](https://github.com/yumilceh/divapy/blob/master/divapy.py#L65)
  * Input arguments:
    * _art_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; n_samples x n_articulators(13) [ndarray] 
  * Key input arguments:
    * _scale_ &nbsp;&nbsp; [bool] (_Default_ = False) 
  * Output arguments:
     *  _aud_  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; n_samples x formant_frequencies(4) [ndarray]
     *  _som_  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; n_samples x somato_out(8) [ndarray]
     *  _outline_  &nbsp;&nbsp;n_samples x max_outline_shape_dim [ndarray]
     *  _af_  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; n_saples x max_af_shape_dim [ndarray]

* [**get_sample**](https://github.com/yumilceh/divapy/blob/master/divapy.py#L351)
  * Input arguments:
    * _art_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; n_articulators(13) [array] 
  * Output arguments:
     *  _aud_  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; formant_frequencies(4) [array]
     *  _som_  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  somato_out(8) [array]
     *  _outline_  &nbsp;&nbsp; vocal tract outline [array]
     *  _af_  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; vocal tract area function[array]
     * _d_   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [float]

* [**get_sound**](https://github.com/yumilceh/divapy/blob/master/divapy.py#L101)
  * Input arguments:
    * _art_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; n_samples x n_articulators(13) [ndarray] 
  * Output arguments:
     *  _sound_  &nbsp;&nbsp;&nbsp; sound signal [array]

* [**get_sound**](https://github.com/yumilceh/divapy/blob/master/divapy.py#L101)
  * Input arguments:
    * _art_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; n_samples x n_articulators(13) [ndarray] 
  * Output arguments:
     *  _sound_  &nbsp;&nbsp;&nbsp; sound signal [array]
 
* [**plot_outline**](https://github.com/yumilceh/divapy/blob/master/divapy.py#L728) 
  * Input arguments:
    * _art_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; n_samples x n_articulators(13) [ndarray]
  * Key input arguments:
    * axes &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [matplotlib Axes] (_Default_=None)
  * Output arguments (axes = None):
    * fig [matplotlib Figure]
    * axes [matplotlib Axes]

* [**play_sound**](https://github.com/yumilceh/divapy/blob/master/divapy.py#L749) 
  * Input arguments:
    * _sound_ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; sound signal [array]


