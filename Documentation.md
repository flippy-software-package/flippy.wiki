# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`namespace `[`fp`](#namespacefp) | flippy's namespace.
`namespace `[`fp::implementation`](#namespacefp_1_1implementation) | The API stability of the functions in the implementation namespace is not guaranteed! Functions that are part of the implementation namespace are not part of the public facing API and are not intended fot the end-user. Since flippy is a headers only library this could not be hidden in source files.

# namespace `fp` <a id="namespacefp"></a>

flippy's namespace.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`fp::Triangulation`](#classfp_1_1Triangulation) | Implementation of [Triangulation](#classfp_1_1Triangulation) of closed two dimensional surfaces in 3D See throughout the documentation the sources are referred to by numbers which can be looked up int the bibliography.
`class `[`fp::vec3`](#classfp_1_1vec3) | Own implementation of a 3D vector. To keep the external dependencies low, flippy implements it's own 3D vector class with basic functionality like dot product and cross product
`struct `[`fp::Node`](#structfp_1_1Node) | 
`struct `[`fp::Nodes`](#structfp_1_1Nodes) | 
`struct `[`fp::BondFlipData`](#structfp_1_1BondFlipData) | A helper struct; keeps track of bond flips. A bond flip can be unsuccessful, e.g. if the requested two nodes that are donating an edge already have too few edges. If the flipp does happen then `common_nn_0` and `common_nn_1` record the ids of nodes that receive new common bond.
`struct `[`fp::Neighbors`](#structfp_1_1Neighbors) | A helper struct; makes addition and subtraction on a ring easier.
`struct `[`fp::Geometry`](#structfp_1_1Geometry) | A helper struct (template) that is used by the triangulation to pass data around in one convenient package.

# class `fp::Triangulation` <a id="classfp_1_1Triangulation"></a>

Implementation of [Triangulation](#classfp_1_1Triangulation) of closed two dimensional surfaces in 3D See throughout the documentation the sources are referred to by numbers which can be looked up int the bibliography.

BIBLIOGRAPHY:

[1] Guillaume Gueguen, Nicolas Destainville, and Manoel Manghi, ‘Fluctuation Tension and Shape Transition of Vesicles: Renormalisation Calculations and Monte Carlo Simulations’, Soft Matter, 13.36 (2017), 6100–6117 [https://doi.org/10.1039/C7SM01272A](https://doi.org/10.1039/C7SM01272A).

[2] Mark Meyer and others, ‘Discrete Differential-Geometry Operators for Triangulated 2-Manifolds’, in Visualization and Mathematics III, ed. by Hans-Christian Hege and Konrad Polthier, Mathematics and Visualization (Berlin, Heidelberg: Springer, 2003), pp. 35–57 [https://doi.org/10.1007/978-3-662-05105-4_2](https://doi.org/10.1007/978-3-662-05105-4_2).

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Triangulation`](#classfp_1_1Triangulation_1a62db6f0069ce8d6739e512feeb5cef41)`() = default` | 
`public inline  explicit `[`Triangulation`](#classfp_1_1Triangulation_1a423d517d969e02f573f5929b0b9ad0ff)`(Json const & nodes_input,Real verlet_radius)` | 
`public inline  `[`Triangulation`](#classfp_1_1Triangulation_1a4b7a538907f98a152434df1ba2711faf)`(Json const & nodes_input,Real R_initial_input,Real verlet_radius)` | 
`public inline  `[`Triangulation`](#classfp_1_1Triangulation_1a6e2d659bc963514f9a2ea2dd6e90fead)`(Index nNodesIter,Real R_initial_input,Real verlet_radius_inp)` | 
`public inline void `[`make_verlet_list`](#classfp_1_1Triangulation_1ac8a83fadaf224cd61ecf45e241689c0d)`()` | 
`public inline void `[`translate_all_nodes`](#classfp_1_1Triangulation_1ab2be1b07f48df1ecf68c8c235db6895a)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & translation_vector)` | 
`public inline void `[`initiate_real_mass_center`](#classfp_1_1Triangulation_1aec491379582ea9929be28fc32326a8ce)`()` | 
`public inline void `[`initiate_simple_mass_center`](#classfp_1_1Triangulation_1a149713398ed5ddfe2bdae10f918f7fd8)`()` | 
`public inline void `[`move_node`](#classfp_1_1Triangulation_1a481edaa7b838afacf7b8b5eee58ea575)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & displacement_vector)` | 
`public inline void `[`emplace_before`](#classfp_1_1Triangulation_1aec513acc3b80bce631c0192397e17b44)`(Index center_node_id,Index anchor_id,Index new_value)` | 
`public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`flip_bond`](#classfp_1_1Triangulation_1a0e3a81c4e31dd614e9317da81a2066f5)`(Index node_id,Index nn_id,Real min_bond_length_square,Real max_bond_length_square)` | 
`public inline void `[`unflip_bond`](#classfp_1_1Triangulation_1abcd130b882df23d65b2541c8785179b9)`(Index node_id,Index nn_id,`[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > const & common_nns)` | 
`public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`make_the_flip`](#classfp_1_1Triangulation_1ab935971c1df4a5d89d1819ac0d3d5e08)`(Index node_id,Index nn_id,Index common_nn_j_m_1,Index common_nn_j_p_1)` | 
`public inline void `[`update_node_geometry`](#classfp_1_1Triangulation_1a5589874c7a4905870eaf6e5a22500352)`(Index node_id)` | 
`public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`get_two_ring_geometry`](#classfp_1_1Triangulation_1abed6286e0cdc14648201de593074f658)`(Index node_id) const` | 
`public inline void `[`update_two_ring_geometry`](#classfp_1_1Triangulation_1afc16e42ed64821c8ba763ed8d37c1d6c)`(Index node_id)` | 
`public inline void `[`ellipse_fy_cell`](#classfp_1_1Triangulation_1a40d79de23d864081daa9b9f543789e7a)`(Real x_stretch,Real y_stretch,Real z_stretch)` | 
`public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`get_diamond_geometry`](#classfp_1_1Triangulation_1af4404ac9ff77a00b80de53092875932b)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1) const` | 
`public inline void `[`update_diamond_geometry`](#classfp_1_1Triangulation_1ab4eba80839915a71fb00014011c939e9)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1)` | 
`public inline Index `[`size`](#classfp_1_1Triangulation_1a1cb8cba0283b347b9542db71f2cc8229)`() const` | 
`public inline const `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#classfp_1_1Triangulation_1ad47b5d4a53d105956eeb5a8d3a3ee13f)`(Index idx) const` | 
`public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`mass_center`](#classfp_1_1Triangulation_1a6f5f2956e2868d54fa006fe7cfa4efd2)`() const` | 
`public inline const `[`Nodes`](#structfp_1_1Nodes)`< Real, Index > & `[`nodes`](#classfp_1_1Triangulation_1ad00e4738119557e9f8ee486393859652)`() const` | 
`public inline Json `[`egg_data`](#classfp_1_1Triangulation_1a75579f39f53a757a30222902b402da2c)`() const` | 
`public inline const `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > & `[`global_geometry`](#classfp_1_1Triangulation_1a8d0836808e98c06b1d873e7b04aa4c51)`() const` | 
`public inline void `[`make_global_geometry`](#classfp_1_1Triangulation_1a5112419d5ba2787eee2b9a23b845c205)`()` | 

## Members

#### `public  `[`Triangulation`](#classfp_1_1Triangulation_1a62db6f0069ce8d6739e512feeb5cef41)`() = default` <a id="classfp_1_1Triangulation_1a62db6f0069ce8d6739e512feeb5cef41"></a>

#### `public inline  explicit `[`Triangulation`](#classfp_1_1Triangulation_1a423d517d969e02f573f5929b0b9ad0ff)`(Json const & nodes_input,Real verlet_radius)` <a id="classfp_1_1Triangulation_1a423d517d969e02f573f5929b0b9ad0ff"></a>

#### `public inline  `[`Triangulation`](#classfp_1_1Triangulation_1a4b7a538907f98a152434df1ba2711faf)`(Json const & nodes_input,Real R_initial_input,Real verlet_radius)` <a id="classfp_1_1Triangulation_1a4b7a538907f98a152434df1ba2711faf"></a>

#### `public inline  `[`Triangulation`](#classfp_1_1Triangulation_1a6e2d659bc963514f9a2ea2dd6e90fead)`(Index nNodesIter,Real R_initial_input,Real verlet_radius_inp)` <a id="classfp_1_1Triangulation_1a6e2d659bc963514f9a2ea2dd6e90fead"></a>

#### `public inline void `[`make_verlet_list`](#classfp_1_1Triangulation_1ac8a83fadaf224cd61ecf45e241689c0d)`()` <a id="classfp_1_1Triangulation_1ac8a83fadaf224cd61ecf45e241689c0d"></a>

#### `public inline void `[`translate_all_nodes`](#classfp_1_1Triangulation_1ab2be1b07f48df1ecf68c8c235db6895a)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & translation_vector)` <a id="classfp_1_1Triangulation_1ab2be1b07f48df1ecf68c8c235db6895a"></a>

#### `public inline void `[`initiate_real_mass_center`](#classfp_1_1Triangulation_1aec491379582ea9929be28fc32326a8ce)`()` <a id="classfp_1_1Triangulation_1aec491379582ea9929be28fc32326a8ce"></a>

#### `public inline void `[`initiate_simple_mass_center`](#classfp_1_1Triangulation_1a149713398ed5ddfe2bdae10f918f7fd8)`()` <a id="classfp_1_1Triangulation_1a149713398ed5ddfe2bdae10f918f7fd8"></a>

#### `public inline void `[`move_node`](#classfp_1_1Triangulation_1a481edaa7b838afacf7b8b5eee58ea575)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & displacement_vector)` <a id="classfp_1_1Triangulation_1a481edaa7b838afacf7b8b5eee58ea575"></a>

#### `public inline void `[`emplace_before`](#classfp_1_1Triangulation_1aec513acc3b80bce631c0192397e17b44)`(Index center_node_id,Index anchor_id,Index new_value)` <a id="classfp_1_1Triangulation_1aec513acc3b80bce631c0192397e17b44"></a>

#### `public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`flip_bond`](#classfp_1_1Triangulation_1a0e3a81c4e31dd614e9317da81a2066f5)`(Index node_id,Index nn_id,Real min_bond_length_square,Real max_bond_length_square)` <a id="classfp_1_1Triangulation_1a0e3a81c4e31dd614e9317da81a2066f5"></a>

#### `public inline void `[`unflip_bond`](#classfp_1_1Triangulation_1abcd130b882df23d65b2541c8785179b9)`(Index node_id,Index nn_id,`[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > const & common_nns)` <a id="classfp_1_1Triangulation_1abcd130b882df23d65b2541c8785179b9"></a>

#### `public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`make_the_flip`](#classfp_1_1Triangulation_1ab935971c1df4a5d89d1819ac0d3d5e08)`(Index node_id,Index nn_id,Index common_nn_j_m_1,Index common_nn_j_p_1)` <a id="classfp_1_1Triangulation_1ab935971c1df4a5d89d1819ac0d3d5e08"></a>

#### `public inline void `[`update_node_geometry`](#classfp_1_1Triangulation_1a5589874c7a4905870eaf6e5a22500352)`(Index node_id)` <a id="classfp_1_1Triangulation_1a5589874c7a4905870eaf6e5a22500352"></a>

#### `public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`get_two_ring_geometry`](#classfp_1_1Triangulation_1abed6286e0cdc14648201de593074f658)`(Index node_id) const` <a id="classfp_1_1Triangulation_1abed6286e0cdc14648201de593074f658"></a>

#### `public inline void `[`update_two_ring_geometry`](#classfp_1_1Triangulation_1afc16e42ed64821c8ba763ed8d37c1d6c)`(Index node_id)` <a id="classfp_1_1Triangulation_1afc16e42ed64821c8ba763ed8d37c1d6c"></a>

#### `public inline void `[`ellipse_fy_cell`](#classfp_1_1Triangulation_1a40d79de23d864081daa9b9f543789e7a)`(Real x_stretch,Real y_stretch,Real z_stretch)` <a id="classfp_1_1Triangulation_1a40d79de23d864081daa9b9f543789e7a"></a>

#### `public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`get_diamond_geometry`](#classfp_1_1Triangulation_1af4404ac9ff77a00b80de53092875932b)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1) const` <a id="classfp_1_1Triangulation_1af4404ac9ff77a00b80de53092875932b"></a>

#### `public inline void `[`update_diamond_geometry`](#classfp_1_1Triangulation_1ab4eba80839915a71fb00014011c939e9)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1)` <a id="classfp_1_1Triangulation_1ab4eba80839915a71fb00014011c939e9"></a>

#### `public inline Index `[`size`](#classfp_1_1Triangulation_1a1cb8cba0283b347b9542db71f2cc8229)`() const` <a id="classfp_1_1Triangulation_1a1cb8cba0283b347b9542db71f2cc8229"></a>

#### `public inline const `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#classfp_1_1Triangulation_1ad47b5d4a53d105956eeb5a8d3a3ee13f)`(Index idx) const` <a id="classfp_1_1Triangulation_1ad47b5d4a53d105956eeb5a8d3a3ee13f"></a>

#### `public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`mass_center`](#classfp_1_1Triangulation_1a6f5f2956e2868d54fa006fe7cfa4efd2)`() const` <a id="classfp_1_1Triangulation_1a6f5f2956e2868d54fa006fe7cfa4efd2"></a>

#### `public inline const `[`Nodes`](#structfp_1_1Nodes)`< Real, Index > & `[`nodes`](#classfp_1_1Triangulation_1ad00e4738119557e9f8ee486393859652)`() const` <a id="classfp_1_1Triangulation_1ad00e4738119557e9f8ee486393859652"></a>

#### `public inline Json `[`egg_data`](#classfp_1_1Triangulation_1a75579f39f53a757a30222902b402da2c)`() const` <a id="classfp_1_1Triangulation_1a75579f39f53a757a30222902b402da2c"></a>

#### `public inline const `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > & `[`global_geometry`](#classfp_1_1Triangulation_1a8d0836808e98c06b1d873e7b04aa4c51)`() const` <a id="classfp_1_1Triangulation_1a8d0836808e98c06b1d873e7b04aa4c51"></a>

#### `public inline void `[`make_global_geometry`](#classfp_1_1Triangulation_1a5112419d5ba2787eee2b9a23b845c205)`()` <a id="classfp_1_1Triangulation_1a5112419d5ba2787eee2b9a23b845c205"></a>

# class `fp::vec3` <a id="classfp_1_1vec3"></a>

Own implementation of a 3D vector. To keep the external dependencies low, flippy implements it's own 3D vector class with basic functionality like dot product and cross product

Example: 
```cpp
 {c++}
fp::vec3<double> v1{1,0,0};
fp::vec3<double> v2{0,0,1};

ASSERT(v1.dot(v2)==0);
ASSERT(v1.cross(v2)==0);
ASSERT(v1-v2==fp::vec3<double>{1,0,-1});
```

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Type `[`x`](#classfp_1_1vec3_1aa9a7dce003d26edca4e2a12d4315c5c3) | 
`public Type `[`y`](#classfp_1_1vec3_1abde243cfa5376826d8f8fcb49c7905e8) | 
`public Type `[`z`](#classfp_1_1vec3_1ae4bf7c6fdf2f0824f123bedfc0a12e80) | 
`public inline void `[`add`](#classfp_1_1vec3_1a02022a7880b8e1357bc637e47acbf14c)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v)` | 
`public inline void `[`subtract`](#classfp_1_1vec3_1a9c4b6212da4ada41499295c3d0bac93c)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v)` | 
`public inline void `[`scale`](#classfp_1_1vec3_1a126aea799a0d144986acd308e6b57a3f)`(Type s)` | 
`public inline Type `[`dot`](#classfp_1_1vec3_1a9f066a07e733b021f34b13ef9f56ac2e)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v) const` | 
`public inline constexpr std::size_t `[`size`](#classfp_1_1vec3_1ae478f294bce40f94f5e8d7f0f16ae530)`() const` | 
`public inline `[`vec3`](#classfp_1_1vec3)`< Type > `[`cross`](#classfp_1_1vec3_1a573750b4b5a77d0d5d653bc877db3ee9)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & other) const` | 
`public inline Type `[`norm`](#classfp_1_1vec3_1a03a4bb34020880b5736d7fea4bf96e37)`() const` | 
`public inline Type `[`norm_square`](#classfp_1_1vec3_1a6d4a65e26517c819410c73e48fd97af7)`() const` | 
`public bool `[`operator==`](#classfp_1_1vec3_1a519a5c10df6ba84ea718b110e44bf177)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & other) const = default` | 
`public template<>`  <br/>`inline requires std::is_integral_v< Index > Type & `[`operator[]`](#classfp_1_1vec3_1a2ccaa905675f6307eff35b0ab20bb0f4)`(Index idx)` | 
`public template<>`  <br/>`inline requires std::is_integral_v< Index > const Type & `[`operator[]`](#classfp_1_1vec3_1acc692497a23c46e47e96ac811ff2f59d)`(Index idx) const` | 

## Members

#### `public Type `[`x`](#classfp_1_1vec3_1aa9a7dce003d26edca4e2a12d4315c5c3) <a id="classfp_1_1vec3_1aa9a7dce003d26edca4e2a12d4315c5c3"></a>

#### `public Type `[`y`](#classfp_1_1vec3_1abde243cfa5376826d8f8fcb49c7905e8) <a id="classfp_1_1vec3_1abde243cfa5376826d8f8fcb49c7905e8"></a>

#### `public Type `[`z`](#classfp_1_1vec3_1ae4bf7c6fdf2f0824f123bedfc0a12e80) <a id="classfp_1_1vec3_1ae4bf7c6fdf2f0824f123bedfc0a12e80"></a>

#### `public inline void `[`add`](#classfp_1_1vec3_1a02022a7880b8e1357bc637e47acbf14c)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v)` <a id="classfp_1_1vec3_1a02022a7880b8e1357bc637e47acbf14c"></a>

#### `public inline void `[`subtract`](#classfp_1_1vec3_1a9c4b6212da4ada41499295c3d0bac93c)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v)` <a id="classfp_1_1vec3_1a9c4b6212da4ada41499295c3d0bac93c"></a>

#### `public inline void `[`scale`](#classfp_1_1vec3_1a126aea799a0d144986acd308e6b57a3f)`(Type s)` <a id="classfp_1_1vec3_1a126aea799a0d144986acd308e6b57a3f"></a>

#### `public inline Type `[`dot`](#classfp_1_1vec3_1a9f066a07e733b021f34b13ef9f56ac2e)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v) const` <a id="classfp_1_1vec3_1a9f066a07e733b021f34b13ef9f56ac2e"></a>

#### `public inline constexpr std::size_t `[`size`](#classfp_1_1vec3_1ae478f294bce40f94f5e8d7f0f16ae530)`() const` <a id="classfp_1_1vec3_1ae478f294bce40f94f5e8d7f0f16ae530"></a>

#### `public inline `[`vec3`](#classfp_1_1vec3)`< Type > `[`cross`](#classfp_1_1vec3_1a573750b4b5a77d0d5d653bc877db3ee9)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & other) const` <a id="classfp_1_1vec3_1a573750b4b5a77d0d5d653bc877db3ee9"></a>

#### `public inline Type `[`norm`](#classfp_1_1vec3_1a03a4bb34020880b5736d7fea4bf96e37)`() const` <a id="classfp_1_1vec3_1a03a4bb34020880b5736d7fea4bf96e37"></a>

#### `public inline Type `[`norm_square`](#classfp_1_1vec3_1a6d4a65e26517c819410c73e48fd97af7)`() const` <a id="classfp_1_1vec3_1a6d4a65e26517c819410c73e48fd97af7"></a>

#### `public bool `[`operator==`](#classfp_1_1vec3_1a519a5c10df6ba84ea718b110e44bf177)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & other) const = default` <a id="classfp_1_1vec3_1a519a5c10df6ba84ea718b110e44bf177"></a>

#### `public template<>`  <br/>`inline requires std::is_integral_v< Index > Type & `[`operator[]`](#classfp_1_1vec3_1a2ccaa905675f6307eff35b0ab20bb0f4)`(Index idx)` <a id="classfp_1_1vec3_1a2ccaa905675f6307eff35b0ab20bb0f4"></a>

#### `public template<>`  <br/>`inline requires std::is_integral_v< Index > const Type & `[`operator[]`](#classfp_1_1vec3_1acc692497a23c46e47e96ac811ff2f59d)`(Index idx) const` <a id="classfp_1_1vec3_1acc692497a23c46e47e96ac811ff2f59d"></a>

# struct `fp::Node` <a id="structfp_1_1Node"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Index `[`id`](#structfp_1_1Node_1ac3c2562845d3acb0784218dbc0c2953e) | This is a DUMB DATA STRUCTURE, meaning that it is not responsible for the coherence of the data that it contains. I.e. it will never check if the curvature is the norm of the curvature vector or if the nn_ids and nn_distances are in the correct order. However it does check the data for consistency. It will match the length of nn_ids and nn_distances. And pop and add both of them together. //Todo this is not yet implemented
`public Real `[`area`](#structfp_1_1Node_1aa4b45bf6cc9ca433ffa5ebd5e0425218) | 
`public Real `[`volume`](#structfp_1_1Node_1a6e92623224738dacef93b5cecddb8bfe) | 
`public Real `[`scaled_curvature_energy`](#structfp_1_1Node_1ae08fa1a421d65cf85a547053f0b17c41) | 
`public `[`vec3`](#classfp_1_1vec3)`< Real > `[`pos`](#structfp_1_1Node_1a39c331bd2ca3414421b4e02df1fd6a8f) | 
`public `[`vec3`](#classfp_1_1vec3)`< Real > `[`curvature_vec`](#structfp_1_1Node_1ad004ee9b0cc444d9641240e81ec5c129) | 
`public std::vector< Index > `[`nn_ids`](#structfp_1_1Node_1a15f5901ff526be0d42709fcab07a68be) | 
`public std::vector< Index > `[`verlet_list`](#structfp_1_1Node_1af59a4ff16fb8927ab7b24973f20a1c7b) | 
`public std::vector< `[`vec3`](#classfp_1_1vec3)`< Real > > `[`nn_distances`](#structfp_1_1Node_1a7bd878c7d6b914a4baf79d7afc8dffef) | 
`public inline void `[`pop_nn`](#structfp_1_1Node_1a8d4d0f30e0be9d903564cc3b4dc08664)`(Index to_pop_nn_id)` | 
`public inline auto `[`find_nns_loc_pointer`](#structfp_1_1Node_1a266bb116f6de52a05bfa5ab200643ab5)`(Index to_pop_nn_id)` | 
`public inline void `[`emplace_nn_id`](#structfp_1_1Node_1aff24785161a22fd887563cd1afe22fcc)`(Index to_emplace_nn_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & to_emplace_nn_pos,Index loc_idx)` | 
`public inline `[`vec3`](#classfp_1_1vec3)`< Real > const  & `[`get_distance_vector_to`](#structfp_1_1Node_1a8b76d3347f49c76431fd52dfb5e527a5)`(Index nn_id) const` | 
`public bool `[`operator==`](#structfp_1_1Node_1a35e927768a0f4fc718ee8fc9155ad7ac)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & other_node) const = default` | 

## Members

#### `public Index `[`id`](#structfp_1_1Node_1ac3c2562845d3acb0784218dbc0c2953e) <a id="structfp_1_1Node_1ac3c2562845d3acb0784218dbc0c2953e"></a>

This is a DUMB DATA STRUCTURE, meaning that it is not responsible for the coherence of the data that it contains. I.e. it will never check if the curvature is the norm of the curvature vector or if the nn_ids and nn_distances are in the correct order. However it does check the data for consistency. It will match the length of nn_ids and nn_distances. And pop and add both of them together. //Todo this is not yet implemented

#### `public Real `[`area`](#structfp_1_1Node_1aa4b45bf6cc9ca433ffa5ebd5e0425218) <a id="structfp_1_1Node_1aa4b45bf6cc9ca433ffa5ebd5e0425218"></a>

#### `public Real `[`volume`](#structfp_1_1Node_1a6e92623224738dacef93b5cecddb8bfe) <a id="structfp_1_1Node_1a6e92623224738dacef93b5cecddb8bfe"></a>

#### `public Real `[`scaled_curvature_energy`](#structfp_1_1Node_1ae08fa1a421d65cf85a547053f0b17c41) <a id="structfp_1_1Node_1ae08fa1a421d65cf85a547053f0b17c41"></a>

#### `public `[`vec3`](#classfp_1_1vec3)`< Real > `[`pos`](#structfp_1_1Node_1a39c331bd2ca3414421b4e02df1fd6a8f) <a id="structfp_1_1Node_1a39c331bd2ca3414421b4e02df1fd6a8f"></a>

#### `public `[`vec3`](#classfp_1_1vec3)`< Real > `[`curvature_vec`](#structfp_1_1Node_1ad004ee9b0cc444d9641240e81ec5c129) <a id="structfp_1_1Node_1ad004ee9b0cc444d9641240e81ec5c129"></a>

#### `public std::vector< Index > `[`nn_ids`](#structfp_1_1Node_1a15f5901ff526be0d42709fcab07a68be) <a id="structfp_1_1Node_1a15f5901ff526be0d42709fcab07a68be"></a>

#### `public std::vector< Index > `[`verlet_list`](#structfp_1_1Node_1af59a4ff16fb8927ab7b24973f20a1c7b) <a id="structfp_1_1Node_1af59a4ff16fb8927ab7b24973f20a1c7b"></a>

#### `public std::vector< `[`vec3`](#classfp_1_1vec3)`< Real > > `[`nn_distances`](#structfp_1_1Node_1a7bd878c7d6b914a4baf79d7afc8dffef) <a id="structfp_1_1Node_1a7bd878c7d6b914a4baf79d7afc8dffef"></a>

#### `public inline void `[`pop_nn`](#structfp_1_1Node_1a8d4d0f30e0be9d903564cc3b4dc08664)`(Index to_pop_nn_id)` <a id="structfp_1_1Node_1a8d4d0f30e0be9d903564cc3b4dc08664"></a>

#### `public inline auto `[`find_nns_loc_pointer`](#structfp_1_1Node_1a266bb116f6de52a05bfa5ab200643ab5)`(Index to_pop_nn_id)` <a id="structfp_1_1Node_1a266bb116f6de52a05bfa5ab200643ab5"></a>

#### `public inline void `[`emplace_nn_id`](#structfp_1_1Node_1aff24785161a22fd887563cd1afe22fcc)`(Index to_emplace_nn_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & to_emplace_nn_pos,Index loc_idx)` <a id="structfp_1_1Node_1aff24785161a22fd887563cd1afe22fcc"></a>

#### `public inline `[`vec3`](#classfp_1_1vec3)`< Real > const  & `[`get_distance_vector_to`](#structfp_1_1Node_1a8b76d3347f49c76431fd52dfb5e527a5)`(Index nn_id) const` <a id="structfp_1_1Node_1a8b76d3347f49c76431fd52dfb5e527a5"></a>

#### `public bool `[`operator==`](#structfp_1_1Node_1a35e927768a0f4fc718ee8fc9155ad7ac)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & other_node) const = default` <a id="structfp_1_1Node_1a35e927768a0f4fc718ee8fc9155ad7ac"></a>

# struct `fp::Nodes` <a id="structfp_1_1Nodes"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > > `[`data`](#structfp_1_1Nodes_1a0e57c384966acf7cc9df0a4361924e2c) | 
`public  `[`Nodes`](#structfp_1_1Nodes_1a4b062b86f52802df9cdbf4fae34e5b16)`() = default` | 
`public inline  `[`Nodes`](#structfp_1_1Nodes_1abff5b08527d4e5f5dbdf61d1934309a3)`(std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index >> data_inp,Real verlet_radius_inp)` | 
`public inline  explicit `[`Nodes`](#structfp_1_1Nodes_1a4267109227b759fb2a4709551ce75ecc)`(Json const & node_dict,Real verlet_radius_inp)` | 
`public inline void `[`make_verlet_list`](#structfp_1_1Nodes_1ac8a83fadaf224cd61ecf45e241689c0d)`()` | 
`public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::iterator `[`begin`](#structfp_1_1Nodes_1a3718b6a2be92b78ca68cb4a59871d846)`()` | 
`public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::const_iterator `[`begin`](#structfp_1_1Nodes_1ad7f12b550ac9501a6461523ff33cf20c)`() const` | 
`public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::iterator `[`end`](#structfp_1_1Nodes_1a2d3d725b56b3f4327b154416ba7779ed)`()` | 
`public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::const_iterator `[`end`](#structfp_1_1Nodes_1a671d3331f59e82349d2a04927dd97df6)`() const` | 
`public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`pos`](#structfp_1_1Nodes_1ac22b702e13e4a9f1169b49d952ebe840)`(Index node_id) const` | 
`public inline void `[`set_pos`](#structfp_1_1Nodes_1a5ffbb0dc528c70e2c27dab302c686c11)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & new_pos)` | 
`public inline void `[`set_pos`](#structfp_1_1Nodes_1ae98ffcd93a2655c6c799c562b1d4a421)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && new_pos)` | 
`public inline void `[`displace`](#structfp_1_1Nodes_1ada64281f3c1752ffa12de1e6814ebe05)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real >const & displ)` | 
`public inline void `[`displace`](#structfp_1_1Nodes_1aa4b3e82b1b8b62f2dbd6bcfe193a318f)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && displ)` | 
`public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`curvature_vec`](#structfp_1_1Nodes_1a4a540c420eecd77425fd809fa17abce7)`(Index node_id) const` | 
`public inline void `[`set_curvature_vec`](#structfp_1_1Nodes_1a38a5b457cf8e7a20e0f7f9f37e952d60)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & new_cv)` | 
`public inline void `[`set_curvature_vec`](#structfp_1_1Nodes_1ab5921dff96f065c1bbc3ee92c0d583d5)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && new_cv)` | 
`public inline Real `[`area`](#structfp_1_1Nodes_1a3948023ce81c5a6b1f8b798bc1c7708d)`(Index node_id) const` | 
`public inline void `[`set_area`](#structfp_1_1Nodes_1a63bc650810415f7771a01e4047ceb6b6)`(Index node_id,Real new_area)` | 
`public inline Real `[`volume`](#structfp_1_1Nodes_1a00b68b4ac089c73a448c817dd8a210eb)`(Index node_id) const` | 
`public inline void `[`set_volume`](#structfp_1_1Nodes_1a2fe294c1a79c3acd14e478088723fac9)`(Index node_id,Real new_volume)` | 
`public inline Real `[`scaled_curvature_energy`](#structfp_1_1Nodes_1a3087f6cc25ce52c12f69979433082ed0)`(Index node_id) const` | 
`public inline void `[`set_scaled_curvature_energy`](#structfp_1_1Nodes_1a279a9727f2714537c90ab499a3ee1790)`(Index node_id,Real new_sce)` | 
`public inline const auto & `[`nn_ids`](#structfp_1_1Nodes_1a1577808e4f35c93d5fa9a67478f62421)`(Index node_id) const` | 
`public inline void `[`set_nn_ids`](#structfp_1_1Nodes_1acf69ff87c3744ada3ff32d2b7a5c8edf)`(Index node_id,std::vector< Index >const & new_nn_ids)` | 
`public inline Index `[`nn_id`](#structfp_1_1Nodes_1adf93177e5ee91227ad6b4b5d6d603590)`(Index node_id,Index loc_nn_index) const` | 
`public inline void `[`set_nn_id`](#structfp_1_1Nodes_1a5566b6918eb92ccaf79835db3f9496d1)`(Index node_id,Index loc_nn_index,Index nn_id)` | 
`public inline void `[`emplace_nn_id`](#structfp_1_1Nodes_1ac57329d2dbbcd54529a7e96f6402b4cd)`(Index node_id,Index to_emplace_nn_id,Index loc_idx)` | 
`public inline const auto & `[`nn_distances`](#structfp_1_1Nodes_1a578fd33e866611c26eea4d3e374e60e4)`(Index node_id) const` | 
`public inline const auto & `[`get_nn_distance_vector_between`](#structfp_1_1Nodes_1a89e81e790d82695bc9b077ed32c4bad1)`(Index node_id,Index nn_id) const` | 
`public inline void `[`set_nn_distance`](#structfp_1_1Nodes_1afd9db5a8fc1119b6cb88a74e54f59049)`(Index node_id,Index loc_nn_index,`[`vec3`](#classfp_1_1vec3)`< Real > && dist)` | 
`public inline void `[`set_nn_distance`](#structfp_1_1Nodes_1acf1bd65fe9fea92ecd104620ad8ca8c0)`(Index node_id,Index loc_nn_index,`[`vec3`](#classfp_1_1vec3)`< Real > const & dist)` | 
`public inline Index `[`size`](#structfp_1_1Nodes_1a1cb8cba0283b347b9542db71f2cc8229)`() const` | 
`public inline `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#structfp_1_1Nodes_1a454903339c693c3cad9e4695cfa03cfe)`(Index idx)` | 
`public inline const `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#structfp_1_1Nodes_1ad47b5d4a53d105956eeb5a8d3a3ee13f)`(Index idx) const` | 
`public inline Json `[`make_data`](#structfp_1_1Nodes_1a5505693f02fa52d104a98a7d1b5268d3)`() const` | 

## Members

#### `public std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > > `[`data`](#structfp_1_1Nodes_1a0e57c384966acf7cc9df0a4361924e2c) <a id="structfp_1_1Nodes_1a0e57c384966acf7cc9df0a4361924e2c"></a>

#### `public  `[`Nodes`](#structfp_1_1Nodes_1a4b062b86f52802df9cdbf4fae34e5b16)`() = default` <a id="structfp_1_1Nodes_1a4b062b86f52802df9cdbf4fae34e5b16"></a>

#### `public inline  `[`Nodes`](#structfp_1_1Nodes_1abff5b08527d4e5f5dbdf61d1934309a3)`(std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index >> data_inp,Real verlet_radius_inp)` <a id="structfp_1_1Nodes_1abff5b08527d4e5f5dbdf61d1934309a3"></a>

#### `public inline  explicit `[`Nodes`](#structfp_1_1Nodes_1a4267109227b759fb2a4709551ce75ecc)`(Json const & node_dict,Real verlet_radius_inp)` <a id="structfp_1_1Nodes_1a4267109227b759fb2a4709551ce75ecc"></a>

#### `public inline void `[`make_verlet_list`](#structfp_1_1Nodes_1ac8a83fadaf224cd61ecf45e241689c0d)`()` <a id="structfp_1_1Nodes_1ac8a83fadaf224cd61ecf45e241689c0d"></a>

#### `public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::iterator `[`begin`](#structfp_1_1Nodes_1a3718b6a2be92b78ca68cb4a59871d846)`()` <a id="structfp_1_1Nodes_1a3718b6a2be92b78ca68cb4a59871d846"></a>

#### `public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::const_iterator `[`begin`](#structfp_1_1Nodes_1ad7f12b550ac9501a6461523ff33cf20c)`() const` <a id="structfp_1_1Nodes_1ad7f12b550ac9501a6461523ff33cf20c"></a>

#### `public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::iterator `[`end`](#structfp_1_1Nodes_1a2d3d725b56b3f4327b154416ba7779ed)`()` <a id="structfp_1_1Nodes_1a2d3d725b56b3f4327b154416ba7779ed"></a>

#### `public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::const_iterator `[`end`](#structfp_1_1Nodes_1a671d3331f59e82349d2a04927dd97df6)`() const` <a id="structfp_1_1Nodes_1a671d3331f59e82349d2a04927dd97df6"></a>

#### `public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`pos`](#structfp_1_1Nodes_1ac22b702e13e4a9f1169b49d952ebe840)`(Index node_id) const` <a id="structfp_1_1Nodes_1ac22b702e13e4a9f1169b49d952ebe840"></a>

#### `public inline void `[`set_pos`](#structfp_1_1Nodes_1a5ffbb0dc528c70e2c27dab302c686c11)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & new_pos)` <a id="structfp_1_1Nodes_1a5ffbb0dc528c70e2c27dab302c686c11"></a>

#### `public inline void `[`set_pos`](#structfp_1_1Nodes_1ae98ffcd93a2655c6c799c562b1d4a421)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && new_pos)` <a id="structfp_1_1Nodes_1ae98ffcd93a2655c6c799c562b1d4a421"></a>

#### `public inline void `[`displace`](#structfp_1_1Nodes_1ada64281f3c1752ffa12de1e6814ebe05)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real >const & displ)` <a id="structfp_1_1Nodes_1ada64281f3c1752ffa12de1e6814ebe05"></a>

#### `public inline void `[`displace`](#structfp_1_1Nodes_1aa4b3e82b1b8b62f2dbd6bcfe193a318f)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && displ)` <a id="structfp_1_1Nodes_1aa4b3e82b1b8b62f2dbd6bcfe193a318f"></a>

#### `public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`curvature_vec`](#structfp_1_1Nodes_1a4a540c420eecd77425fd809fa17abce7)`(Index node_id) const` <a id="structfp_1_1Nodes_1a4a540c420eecd77425fd809fa17abce7"></a>

#### `public inline void `[`set_curvature_vec`](#structfp_1_1Nodes_1a38a5b457cf8e7a20e0f7f9f37e952d60)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & new_cv)` <a id="structfp_1_1Nodes_1a38a5b457cf8e7a20e0f7f9f37e952d60"></a>

#### `public inline void `[`set_curvature_vec`](#structfp_1_1Nodes_1ab5921dff96f065c1bbc3ee92c0d583d5)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && new_cv)` <a id="structfp_1_1Nodes_1ab5921dff96f065c1bbc3ee92c0d583d5"></a>

#### `public inline Real `[`area`](#structfp_1_1Nodes_1a3948023ce81c5a6b1f8b798bc1c7708d)`(Index node_id) const` <a id="structfp_1_1Nodes_1a3948023ce81c5a6b1f8b798bc1c7708d"></a>

#### `public inline void `[`set_area`](#structfp_1_1Nodes_1a63bc650810415f7771a01e4047ceb6b6)`(Index node_id,Real new_area)` <a id="structfp_1_1Nodes_1a63bc650810415f7771a01e4047ceb6b6"></a>

#### `public inline Real `[`volume`](#structfp_1_1Nodes_1a00b68b4ac089c73a448c817dd8a210eb)`(Index node_id) const` <a id="structfp_1_1Nodes_1a00b68b4ac089c73a448c817dd8a210eb"></a>

#### `public inline void `[`set_volume`](#structfp_1_1Nodes_1a2fe294c1a79c3acd14e478088723fac9)`(Index node_id,Real new_volume)` <a id="structfp_1_1Nodes_1a2fe294c1a79c3acd14e478088723fac9"></a>

#### `public inline Real `[`scaled_curvature_energy`](#structfp_1_1Nodes_1a3087f6cc25ce52c12f69979433082ed0)`(Index node_id) const` <a id="structfp_1_1Nodes_1a3087f6cc25ce52c12f69979433082ed0"></a>

#### `public inline void `[`set_scaled_curvature_energy`](#structfp_1_1Nodes_1a279a9727f2714537c90ab499a3ee1790)`(Index node_id,Real new_sce)` <a id="structfp_1_1Nodes_1a279a9727f2714537c90ab499a3ee1790"></a>

#### `public inline const auto & `[`nn_ids`](#structfp_1_1Nodes_1a1577808e4f35c93d5fa9a67478f62421)`(Index node_id) const` <a id="structfp_1_1Nodes_1a1577808e4f35c93d5fa9a67478f62421"></a>

#### `public inline void `[`set_nn_ids`](#structfp_1_1Nodes_1acf69ff87c3744ada3ff32d2b7a5c8edf)`(Index node_id,std::vector< Index >const & new_nn_ids)` <a id="structfp_1_1Nodes_1acf69ff87c3744ada3ff32d2b7a5c8edf"></a>

#### `public inline Index `[`nn_id`](#structfp_1_1Nodes_1adf93177e5ee91227ad6b4b5d6d603590)`(Index node_id,Index loc_nn_index) const` <a id="structfp_1_1Nodes_1adf93177e5ee91227ad6b4b5d6d603590"></a>

#### `public inline void `[`set_nn_id`](#structfp_1_1Nodes_1a5566b6918eb92ccaf79835db3f9496d1)`(Index node_id,Index loc_nn_index,Index nn_id)` <a id="structfp_1_1Nodes_1a5566b6918eb92ccaf79835db3f9496d1"></a>

#### `public inline void `[`emplace_nn_id`](#structfp_1_1Nodes_1ac57329d2dbbcd54529a7e96f6402b4cd)`(Index node_id,Index to_emplace_nn_id,Index loc_idx)` <a id="structfp_1_1Nodes_1ac57329d2dbbcd54529a7e96f6402b4cd"></a>

#### `public inline const auto & `[`nn_distances`](#structfp_1_1Nodes_1a578fd33e866611c26eea4d3e374e60e4)`(Index node_id) const` <a id="structfp_1_1Nodes_1a578fd33e866611c26eea4d3e374e60e4"></a>

#### `public inline const auto & `[`get_nn_distance_vector_between`](#structfp_1_1Nodes_1a89e81e790d82695bc9b077ed32c4bad1)`(Index node_id,Index nn_id) const` <a id="structfp_1_1Nodes_1a89e81e790d82695bc9b077ed32c4bad1"></a>

#### `public inline void `[`set_nn_distance`](#structfp_1_1Nodes_1afd9db5a8fc1119b6cb88a74e54f59049)`(Index node_id,Index loc_nn_index,`[`vec3`](#classfp_1_1vec3)`< Real > && dist)` <a id="structfp_1_1Nodes_1afd9db5a8fc1119b6cb88a74e54f59049"></a>

#### `public inline void `[`set_nn_distance`](#structfp_1_1Nodes_1acf1bd65fe9fea92ecd104620ad8ca8c0)`(Index node_id,Index loc_nn_index,`[`vec3`](#classfp_1_1vec3)`< Real > const & dist)` <a id="structfp_1_1Nodes_1acf1bd65fe9fea92ecd104620ad8ca8c0"></a>

#### `public inline Index `[`size`](#structfp_1_1Nodes_1a1cb8cba0283b347b9542db71f2cc8229)`() const` <a id="structfp_1_1Nodes_1a1cb8cba0283b347b9542db71f2cc8229"></a>

#### `public inline `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#structfp_1_1Nodes_1a454903339c693c3cad9e4695cfa03cfe)`(Index idx)` <a id="structfp_1_1Nodes_1a454903339c693c3cad9e4695cfa03cfe"></a>

#### `public inline const `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#structfp_1_1Nodes_1ad47b5d4a53d105956eeb5a8d3a3ee13f)`(Index idx) const` <a id="structfp_1_1Nodes_1ad47b5d4a53d105956eeb5a8d3a3ee13f"></a>

#### `public inline Json `[`make_data`](#structfp_1_1Nodes_1a5505693f02fa52d104a98a7d1b5268d3)`() const` <a id="structfp_1_1Nodes_1a5505693f02fa52d104a98a7d1b5268d3"></a>

# struct `fp::BondFlipData` <a id="structfp_1_1BondFlipData"></a>

A helper struct; keeps track of bond flips. A bond flip can be unsuccessful, e.g. if the requested two nodes that are donating an edge already have too few edges. If the flipp does happen then `common_nn_0` and `common_nn_1` record the ids of nodes that receive new common bond.

```cpp
   common_nn_0
    /         \
  /            \
node -------- nn_id
 \             /
  \           /
  common_nn_1
```

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`flipped`](#structfp_1_1BondFlipData_1afad0f359fd4d0fafd6cc51d58dc53ba6) | 
`public Index `[`common_nn_0`](#structfp_1_1BondFlipData_1a4f86f809ce0ee8261909ee81048b4eae) | 
`public Index `[`common_nn_1`](#structfp_1_1BondFlipData_1a73861c43efded7ca093035fd20f57f98) | 

## Members

#### `public bool `[`flipped`](#structfp_1_1BondFlipData_1afad0f359fd4d0fafd6cc51d58dc53ba6) <a id="structfp_1_1BondFlipData_1afad0f359fd4d0fafd6cc51d58dc53ba6"></a>

#### `public Index `[`common_nn_0`](#structfp_1_1BondFlipData_1a4f86f809ce0ee8261909ee81048b4eae) <a id="structfp_1_1BondFlipData_1a4f86f809ce0ee8261909ee81048b4eae"></a>

#### `public Index `[`common_nn_1`](#structfp_1_1BondFlipData_1a73861c43efded7ca093035fd20f57f98) <a id="structfp_1_1BondFlipData_1a73861c43efded7ca093035fd20f57f98"></a>

# struct `fp::Neighbors` <a id="structfp_1_1Neighbors"></a>

A helper struct; makes addition and subtraction on a ring easier.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Index `[`j_m_1`](#structfp_1_1Neighbors_1a3ae5b4cc93d0afd11e822ae526a2100c) | 
`public Index `[`j_p_1`](#structfp_1_1Neighbors_1a6a2c926e046333867631fd8629df3ccd) | 

## Members

#### `public Index `[`j_m_1`](#structfp_1_1Neighbors_1a3ae5b4cc93d0afd11e822ae526a2100c) <a id="structfp_1_1Neighbors_1a3ae5b4cc93d0afd11e822ae526a2100c"></a>

#### `public Index `[`j_p_1`](#structfp_1_1Neighbors_1a6a2c926e046333867631fd8629df3ccd) <a id="structfp_1_1Neighbors_1a6a2c926e046333867631fd8629df3ccd"></a>

# struct `fp::Geometry` <a id="structfp_1_1Geometry"></a>

A helper struct (template) that is used by the triangulation to pass data around in one convenient package.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Real `[`area`](#structfp_1_1Geometry_1aa4b45bf6cc9ca433ffa5ebd5e0425218) | 
`public Real `[`volume`](#structfp_1_1Geometry_1a6e92623224738dacef93b5cecddb8bfe) | 
`public Real `[`dA_K2`](#structfp_1_1Geometry_1a35e3679fc6c339a776da78ac4f710f84) | 
`public inline  `[`Geometry`](#structfp_1_1Geometry_1addb32f0091124e3b461bec6677b2e17b)`()` | 
`public inline  explicit `[`Geometry`](#structfp_1_1Geometry_1aed50c5751c375dd5b0d9c6b5cf776fc7)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` | 
`public inline  `[`Geometry`](#structfp_1_1Geometry_1ac1c8c6abdf9561e6da1b518ac01fe2ad)`(Real area_inp,Real volume_inp,Real dA_K2_inp)` | 
`public inline void `[`operator+=`](#structfp_1_1Geometry_1aa9d3328bf7a9942b9cf8402873a1b2c3)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` | 

## Members

#### `public Real `[`area`](#structfp_1_1Geometry_1aa4b45bf6cc9ca433ffa5ebd5e0425218) <a id="structfp_1_1Geometry_1aa4b45bf6cc9ca433ffa5ebd5e0425218"></a>

#### `public Real `[`volume`](#structfp_1_1Geometry_1a6e92623224738dacef93b5cecddb8bfe) <a id="structfp_1_1Geometry_1a6e92623224738dacef93b5cecddb8bfe"></a>

#### `public Real `[`dA_K2`](#structfp_1_1Geometry_1a35e3679fc6c339a776da78ac4f710f84) <a id="structfp_1_1Geometry_1a35e3679fc6c339a776da78ac4f710f84"></a>

#### `public inline  `[`Geometry`](#structfp_1_1Geometry_1addb32f0091124e3b461bec6677b2e17b)`()` <a id="structfp_1_1Geometry_1addb32f0091124e3b461bec6677b2e17b"></a>

#### `public inline  explicit `[`Geometry`](#structfp_1_1Geometry_1aed50c5751c375dd5b0d9c6b5cf776fc7)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` <a id="structfp_1_1Geometry_1aed50c5751c375dd5b0d9c6b5cf776fc7"></a>

#### `public inline  `[`Geometry`](#structfp_1_1Geometry_1ac1c8c6abdf9561e6da1b518ac01fe2ad)`(Real area_inp,Real volume_inp,Real dA_K2_inp)` <a id="structfp_1_1Geometry_1ac1c8c6abdf9561e6da1b518ac01fe2ad"></a>

#### `public inline void `[`operator+=`](#structfp_1_1Geometry_1aa9d3328bf7a9942b9cf8402873a1b2c3)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` <a id="structfp_1_1Geometry_1aa9d3328bf7a9942b9cf8402873a1b2c3"></a>

# namespace `fp::implementation` <a id="namespacefp_1_1implementation"></a>

The API stability of the functions in the implementation namespace is not guaranteed! Functions that are part of the implementation namespace are not part of the public facing API and are not intended fot the end-user. Since flippy is a headers only library this could not be hidden in source files.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`enum `[`TriangleRegion`](#namespacefp_1_1implementation_1af2a14196b0a3a9dc1633cd8cc92e5615)            | 
`public template<>`  <br/>`requires std::is_integral_v< Index > std::string `[`hash_node`](#namespacefp_1_1implementation_1aced7b410ceb7f8538fccac2d8fd2d9e3)`(Index i)`            | 
`public template<>`  <br/>`requires std::is_integral_v< Index > std::string `[`hash_node`](#namespacefp_1_1implementation_1af2c32c7cd5339fd175662556cc1c88e8)`(Index i,Index j,Index n)`            | 
`public template<>`  <br/>`requires std::is_integral_v< Index > std::string `[`hash_node`](#namespacefp_1_1implementation_1aa2d9aabcebebcbe09c423f124e324e74)`(Index c0,Index c1,Index c2,Index i,Index j)`            | 
`public template<>`  <br/>[`vec3`](#classfp_1_1vec3)`< Real > `[`r_S1`](#namespacefp_1_1implementation_1acda838ddebeb4a2c5cdeb4b5d8b7fff3)`(Real R,Real t,Real f)`            | 
`public template<>`  <br/>`std::unordered_map< std::string, `[`SimpleNodeData`](#structfp_1_1implementation_1_1SimpleNodeData)`< Real, Index > > `[`make_corner_nodes`](#namespacefp_1_1implementation_1a0f399177ff3d0b9506f434cfe5676117)`()`            | 
`public template<>`  <br/>`TriangleRegion `[`get_region`](#namespacefp_1_1implementation_1a42049d484c546d2f2cfbae93b0c53ca9)`(Index i,Index j,Index sizeMinOne)`            | 
`public template<>`  <br/>`std::string `[`hash_any`](#namespacefp_1_1implementation_1adc32fb695418538bafe0700f8d5ec61f)`(Index c0,Index c1,Index c2,Index i,Index j,Index maxIdx)`            | 
`public template<>`  <br/>`std::vector< std::string > `[`neighbour_hash_vec`](#namespacefp_1_1implementation_1ada625aea86e1246c0c06be8210333258)`(Index c0,Index c1,Index c2,Index i,Index j,Index maxIdx)`            | 
`public template<>`  <br/>[`vec3`](#classfp_1_1vec3)`< Real > `[`get_pos`](#namespacefp_1_1implementation_1addf2856ada35da5843bbf79d8d0490d9)`(`[`vec3`](#classfp_1_1vec3)`< Real >const & p0,`[`vec3`](#classfp_1_1vec3)`< Real >const & p1,`[`vec3`](#classfp_1_1vec3)`< Real >const & p2,Index i,Index j,Index maxIdx)`            | 
`public template<>`  <br/>`std::tuple< Index, Index, Index > `[`get_sorted_face_nodes`](#namespacefp_1_1implementation_1a403cf9d34b4be441c2af98e1eabcaaaa)`(std::array< int, 3 > face)`            | 
`public template<>`  <br/>`void `[`make_face_nodes`](#namespacefp_1_1implementation_1a73d7bf575429a2f9499811a43588c3d3)`(std::unordered_map< std::string, `[`SimpleNodeData`](#structfp_1_1implementation_1_1SimpleNodeData)`< Real, Index >> & node_cache,Index nIter)`            | 
`struct `[`fp::implementation::SimpleNodeData`](#structfp_1_1implementation_1_1SimpleNodeData) | 

## Members

#### `enum `[`TriangleRegion`](#namespacefp_1_1implementation_1af2a14196b0a3a9dc1633cd8cc92e5615) <a id="namespacefp_1_1implementation_1af2a14196b0a3a9dc1633cd8cc92e5615"></a>

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
TOP_CORNER            | 
BOTTOM_LEFT_CORNER            | 
BOTTOM_RIGHT_CORNER            | 
LEFT_EDGE            | 
BOTTOM_EDGE            | 
DIAGONAL_EDGE            | 
BULK            | 

#### `public template<>`  <br/>`requires std::is_integral_v< Index > std::string `[`hash_node`](#namespacefp_1_1implementation_1aced7b410ceb7f8538fccac2d8fd2d9e3)`(Index i)` <a id="namespacefp_1_1implementation_1aced7b410ceb7f8538fccac2d8fd2d9e3"></a>

#### `public template<>`  <br/>`requires std::is_integral_v< Index > std::string `[`hash_node`](#namespacefp_1_1implementation_1af2c32c7cd5339fd175662556cc1c88e8)`(Index i,Index j,Index n)` <a id="namespacefp_1_1implementation_1af2c32c7cd5339fd175662556cc1c88e8"></a>

#### `public template<>`  <br/>`requires std::is_integral_v< Index > std::string `[`hash_node`](#namespacefp_1_1implementation_1aa2d9aabcebebcbe09c423f124e324e74)`(Index c0,Index c1,Index c2,Index i,Index j)` <a id="namespacefp_1_1implementation_1aa2d9aabcebebcbe09c423f124e324e74"></a>

#### `public template<>`  <br/>[`vec3`](#classfp_1_1vec3)`< Real > `[`r_S1`](#namespacefp_1_1implementation_1acda838ddebeb4a2c5cdeb4b5d8b7fff3)`(Real R,Real t,Real f)` <a id="namespacefp_1_1implementation_1acda838ddebeb4a2c5cdeb4b5d8b7fff3"></a>

#### `public template<>`  <br/>`std::unordered_map< std::string, `[`SimpleNodeData`](#structfp_1_1implementation_1_1SimpleNodeData)`< Real, Index > > `[`make_corner_nodes`](#namespacefp_1_1implementation_1a0f399177ff3d0b9506f434cfe5676117)`()` <a id="namespacefp_1_1implementation_1a0f399177ff3d0b9506f434cfe5676117"></a>

#### `public template<>`  <br/>`TriangleRegion `[`get_region`](#namespacefp_1_1implementation_1a42049d484c546d2f2cfbae93b0c53ca9)`(Index i,Index j,Index sizeMinOne)` <a id="namespacefp_1_1implementation_1a42049d484c546d2f2cfbae93b0c53ca9"></a>

#### `public template<>`  <br/>`std::string `[`hash_any`](#namespacefp_1_1implementation_1adc32fb695418538bafe0700f8d5ec61f)`(Index c0,Index c1,Index c2,Index i,Index j,Index maxIdx)` <a id="namespacefp_1_1implementation_1adc32fb695418538bafe0700f8d5ec61f"></a>

#### `public template<>`  <br/>`std::vector< std::string > `[`neighbour_hash_vec`](#namespacefp_1_1implementation_1ada625aea86e1246c0c06be8210333258)`(Index c0,Index c1,Index c2,Index i,Index j,Index maxIdx)` <a id="namespacefp_1_1implementation_1ada625aea86e1246c0c06be8210333258"></a>

#### `public template<>`  <br/>[`vec3`](#classfp_1_1vec3)`< Real > `[`get_pos`](#namespacefp_1_1implementation_1addf2856ada35da5843bbf79d8d0490d9)`(`[`vec3`](#classfp_1_1vec3)`< Real >const & p0,`[`vec3`](#classfp_1_1vec3)`< Real >const & p1,`[`vec3`](#classfp_1_1vec3)`< Real >const & p2,Index i,Index j,Index maxIdx)` <a id="namespacefp_1_1implementation_1addf2856ada35da5843bbf79d8d0490d9"></a>

#### `public template<>`  <br/>`std::tuple< Index, Index, Index > `[`get_sorted_face_nodes`](#namespacefp_1_1implementation_1a403cf9d34b4be441c2af98e1eabcaaaa)`(std::array< int, 3 > face)` <a id="namespacefp_1_1implementation_1a403cf9d34b4be441c2af98e1eabcaaaa"></a>

#### `public template<>`  <br/>`void `[`make_face_nodes`](#namespacefp_1_1implementation_1a73d7bf575429a2f9499811a43588c3d3)`(std::unordered_map< std::string, `[`SimpleNodeData`](#structfp_1_1implementation_1_1SimpleNodeData)`< Real, Index >> & node_cache,Index nIter)` <a id="namespacefp_1_1implementation_1a73d7bf575429a2f9499811a43588c3d3"></a>

# struct `fp::implementation::SimpleNodeData` <a id="structfp_1_1implementation_1_1SimpleNodeData"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`hash`](#structfp_1_1implementation_1_1SimpleNodeData_1a7a993131c9ab1a8b1e0bd06f6993cb0b) | 
`public Index `[`id`](#structfp_1_1implementation_1_1SimpleNodeData_1ac3c2562845d3acb0784218dbc0c2953e) | 
`public `[`vec3`](#classfp_1_1vec3)`< Real > `[`pos`](#structfp_1_1implementation_1_1SimpleNodeData_1a39c331bd2ca3414421b4e02df1fd6a8f) | 
`public std::unordered_set< std::string > `[`nn_hashes`](#structfp_1_1implementation_1_1SimpleNodeData_1a9a5db583419d41ddab4781d120267003) | 

## Members

#### `public std::string `[`hash`](#structfp_1_1implementation_1_1SimpleNodeData_1a7a993131c9ab1a8b1e0bd06f6993cb0b) <a id="structfp_1_1implementation_1_1SimpleNodeData_1a7a993131c9ab1a8b1e0bd06f6993cb0b"></a>

#### `public Index `[`id`](#structfp_1_1implementation_1_1SimpleNodeData_1ac3c2562845d3acb0784218dbc0c2953e) <a id="structfp_1_1implementation_1_1SimpleNodeData_1ac3c2562845d3acb0784218dbc0c2953e"></a>

#### `public `[`vec3`](#classfp_1_1vec3)`< Real > `[`pos`](#structfp_1_1implementation_1_1SimpleNodeData_1a39c331bd2ca3414421b4e02df1fd6a8f) <a id="structfp_1_1implementation_1_1SimpleNodeData_1a39c331bd2ca3414421b4e02df1fd6a8f"></a>

#### `public std::unordered_set< std::string > `[`nn_hashes`](#structfp_1_1implementation_1_1SimpleNodeData_1a9a5db583419d41ddab4781d120267003) <a id="structfp_1_1implementation_1_1SimpleNodeData_1a9a5db583419d41ddab4781d120267003"></a>

Generated by [Moxygen](https://sourcey.com/moxygen)