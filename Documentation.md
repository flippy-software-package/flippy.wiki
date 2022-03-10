# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`namespace `[`fp`](#namespacefp) | flippy's namespace.
`namespace `[`fp::implementation`](#namespacefp_1_1implementation) | The API stability of the functions in the implementation namespace is not guaranteed! Functions that are part of the implementation namespace are not part of the public facing API and are not intended fot the end-user. Since flippy is a headers only library this could not be hidden in source files.

# namespace `fp` <a id="namespacefp"></a>

flippy's namespace.

All class methods in flippy use similar prefix based nomenclature

prefix   |description
--------- | ---------
calculate_   |Indicates that a calculation will happen when the method is called, which might be expensive.
[action]_   |[action]_ could be move_ or flip_ or any other descriptor. This prefixes indicate a state change and are usually expensive.
[no prefix]   |usually signifies functions that return a constant reference to a private member (some people use get_ prefix for this).
Example: In the triangulation class `mass_center()` returns a const reference to the private member `mass_center.`

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`enum `[`TriangulationType`](#namespacefp_1a6ac3c08b4c402e40a3f270818345078a)            | 
`class `[`fp::MonteCarloUpdater`](#classfp_1_1MonteCarloUpdater) | 
`class `[`fp::Triangulation`](#classfp_1_1Triangulation) | Implementation of [Triangulation](#classfp_1_1Triangulation) of closed two dimensional surfaces in 3D See throughout the documentation the sources are referred to by numbers which can be looked up int the bibliography.
`class `[`fp::vec3`](#classfp_1_1vec3) | Internal implementation of a 3D vector.
`struct `[`fp::Node`](#structfp_1_1Node) | This is a DUMB DATA STRUCTURE, meaning that it is not responsible for the coherence of the data that it contains. I.e. it will never check if the curvature is the norm of the curvature vector or if the nn_ids and nn_distances are in the correct order. However it does check the data for consistency. It will match the length of nn_ids and nn_distances. And pop and add both of them together.
`struct `[`fp::Nodes`](#structfp_1_1Nodes) | 
`struct `[`fp::BondFlipData`](#structfp_1_1BondFlipData) | A helper struct; keeps track of bond flips. A bond flip can be unsuccessful, e.g. if the requested two nodes that are donating an edge already have too few edges. If the flipp does happen then `common_nn_0` and `common_nn_1` record the ids of nodes that receive new common bond.
`struct `[`fp::Neighbors`](#structfp_1_1Neighbors) | A helper struct; makes addition and subtraction on a ring easier.
`struct `[`fp::Geometry`](#structfp_1_1Geometry) | A helper struct (template) that is used by the triangulation to pass data around in one convenient package.

## Members

#### `enum `[`TriangulationType`](#namespacefp_1a6ac3c08b4c402e40a3f270818345078a) <a id="namespacefp_1a6ac3c08b4c402e40a3f270818345078a"></a>

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
SPHERICAL_TRIANGULATION            | 
PLANAR_TRIANGULATION            | 

# class `fp::MonteCarloUpdater` <a id="classfp_1_1MonteCarloUpdater"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`MonteCarloUpdater`](#classfp_1_1MonteCarloUpdater_1ac3e7246b13537a6c2df34e5334289c80)`(`[`fp::Triangulation`](#classfp_1_1Triangulation)`< Real, Index, triangulation_type > & triangulation_inp,EnergyFunctionParameters const & prms_inp,std::function< Real(`[`fp::Node](#structfp_1_1Node)< Real, Index > const &, [fp::Triangulation`](#classfp_1_1Triangulation)< Real, Index, triangulation_type > const &, EnergyFunctionParameters const &)`> energy_function_inp,RandomNumberEngine & rng_inp,Real min_bond_length,Real max_bond_length)` | 
`public inline bool `[`move_needs_undoing`](#classfp_1_1MonteCarloUpdater_1a7e172728bb0764e21ba1e44aa76cce83)`()` | 
`public inline bool `[`new_neighbour_distances_are_between_min_and_max_length`](#classfp_1_1MonteCarloUpdater_1ada3c8ad8d719671d9dedecd3ec9bbd2b)`(`[`fp::Node`](#structfp_1_1Node)`< Real, Index > const & node,`[`fp::vec3`](#classfp_1_1vec3)`< Real > const & displacement)` | 
`public inline bool `[`new_next_neighbour_distances_are_between_min_and_max_length`](#classfp_1_1MonteCarloUpdater_1ad985050d8f094aa3d577df33eac9242d)`(`[`fp::Node`](#structfp_1_1Node)`< Real, Index > const & node,`[`fp::vec3`](#classfp_1_1vec3)`< Real > const & displacement)` | 
`public inline bool `[`new_verlet_neighbour_distances_are_between_min_and_max_length`](#classfp_1_1MonteCarloUpdater_1a6a064bcdc7395374ab73913e364f1f81)`(`[`fp::Node`](#structfp_1_1Node)`< Real, Index > const & node,`[`fp::vec3`](#classfp_1_1vec3)`< Real > const & displacement)` | 
`public inline void `[`move_MC_updater`](#classfp_1_1MonteCarloUpdater_1ac3e40c3b93bf2bf6f2b08291357503be)`(`[`fp::Node`](#structfp_1_1Node)`< Real, Index > const & node,`[`fp::vec3`](#classfp_1_1vec3)`< Real > const & displacement)` | 
`public inline void `[`flip_MC_updater`](#classfp_1_1MonteCarloUpdater_1a8de725c1ae28fd44d096ffb82467b598)`(`[`fp::Node`](#structfp_1_1Node)`< Real, Index > const & node)` | 
`public inline void `[`reset_kBT`](#classfp_1_1MonteCarloUpdater_1a919b68a956bf4875eecab53dbc950a57)`(Real kBT)` | 
`public inline Real `[`kBT`](#classfp_1_1MonteCarloUpdater_1a4e3b7ba1838866d8e4968a404deb5c94)`()` | 
`public inline unsigned long `[`move_attempt_count`](#classfp_1_1MonteCarloUpdater_1a419e39432ab410ba04dd1ea6fcad38e3)`() const` | 
`public inline unsigned long `[`bond_length_move_rejection_count`](#classfp_1_1MonteCarloUpdater_1aedba837fd1d1336a03900b0cbf771cd8)`() const` | 
`public inline unsigned long `[`move_back_count`](#classfp_1_1MonteCarloUpdater_1a0afcfe92c1f0f52affb1572521d88df4)`() const` | 
`public inline unsigned long `[`flip_attempt_count`](#classfp_1_1MonteCarloUpdater_1a1b16f05da5a695e7171c415327b6bf49)`() const` | 
`public inline unsigned long `[`bond_length_flip_rejection_count`](#classfp_1_1MonteCarloUpdater_1a43985749fca7d36119d07c163de7f792)`() const` | 
`public inline unsigned long `[`flip_back_count`](#classfp_1_1MonteCarloUpdater_1ad98d8bef250c2b7c533b6694e8e00d2d)`() const` | 

## Members

#### `public inline  `[`MonteCarloUpdater`](#classfp_1_1MonteCarloUpdater_1ac3e7246b13537a6c2df34e5334289c80)`(`[`fp::Triangulation`](#classfp_1_1Triangulation)`< Real, Index, triangulation_type > & triangulation_inp,EnergyFunctionParameters const & prms_inp,std::function< Real(`[`fp::Node](#structfp_1_1Node)< Real, Index > const &, [fp::Triangulation`](#classfp_1_1Triangulation)< Real, Index, triangulation_type > const &, EnergyFunctionParameters const &)`> energy_function_inp,RandomNumberEngine & rng_inp,Real min_bond_length,Real max_bond_length)` <a id="classfp_1_1MonteCarloUpdater_1ac3e7246b13537a6c2df34e5334289c80"></a>

#### `public inline bool `[`move_needs_undoing`](#classfp_1_1MonteCarloUpdater_1a7e172728bb0764e21ba1e44aa76cce83)`()` <a id="classfp_1_1MonteCarloUpdater_1a7e172728bb0764e21ba1e44aa76cce83"></a>

#### `public inline bool `[`new_neighbour_distances_are_between_min_and_max_length`](#classfp_1_1MonteCarloUpdater_1ada3c8ad8d719671d9dedecd3ec9bbd2b)`(`[`fp::Node`](#structfp_1_1Node)`< Real, Index > const & node,`[`fp::vec3`](#classfp_1_1vec3)`< Real > const & displacement)` <a id="classfp_1_1MonteCarloUpdater_1ada3c8ad8d719671d9dedecd3ec9bbd2b"></a>

#### `public inline bool `[`new_next_neighbour_distances_are_between_min_and_max_length`](#classfp_1_1MonteCarloUpdater_1ad985050d8f094aa3d577df33eac9242d)`(`[`fp::Node`](#structfp_1_1Node)`< Real, Index > const & node,`[`fp::vec3`](#classfp_1_1vec3)`< Real > const & displacement)` <a id="classfp_1_1MonteCarloUpdater_1ad985050d8f094aa3d577df33eac9242d"></a>

#### `public inline bool `[`new_verlet_neighbour_distances_are_between_min_and_max_length`](#classfp_1_1MonteCarloUpdater_1a6a064bcdc7395374ab73913e364f1f81)`(`[`fp::Node`](#structfp_1_1Node)`< Real, Index > const & node,`[`fp::vec3`](#classfp_1_1vec3)`< Real > const & displacement)` <a id="classfp_1_1MonteCarloUpdater_1a6a064bcdc7395374ab73913e364f1f81"></a>

#### `public inline void `[`move_MC_updater`](#classfp_1_1MonteCarloUpdater_1ac3e40c3b93bf2bf6f2b08291357503be)`(`[`fp::Node`](#structfp_1_1Node)`< Real, Index > const & node,`[`fp::vec3`](#classfp_1_1vec3)`< Real > const & displacement)` <a id="classfp_1_1MonteCarloUpdater_1ac3e40c3b93bf2bf6f2b08291357503be"></a>

#### `public inline void `[`flip_MC_updater`](#classfp_1_1MonteCarloUpdater_1a8de725c1ae28fd44d096ffb82467b598)`(`[`fp::Node`](#structfp_1_1Node)`< Real, Index > const & node)` <a id="classfp_1_1MonteCarloUpdater_1a8de725c1ae28fd44d096ffb82467b598"></a>

#### `public inline void `[`reset_kBT`](#classfp_1_1MonteCarloUpdater_1a919b68a956bf4875eecab53dbc950a57)`(Real kBT)` <a id="classfp_1_1MonteCarloUpdater_1a919b68a956bf4875eecab53dbc950a57"></a>

#### `public inline Real `[`kBT`](#classfp_1_1MonteCarloUpdater_1a4e3b7ba1838866d8e4968a404deb5c94)`()` <a id="classfp_1_1MonteCarloUpdater_1a4e3b7ba1838866d8e4968a404deb5c94"></a>

#### `public inline unsigned long `[`move_attempt_count`](#classfp_1_1MonteCarloUpdater_1a419e39432ab410ba04dd1ea6fcad38e3)`() const` <a id="classfp_1_1MonteCarloUpdater_1a419e39432ab410ba04dd1ea6fcad38e3"></a>

#### `public inline unsigned long `[`bond_length_move_rejection_count`](#classfp_1_1MonteCarloUpdater_1aedba837fd1d1336a03900b0cbf771cd8)`() const` <a id="classfp_1_1MonteCarloUpdater_1aedba837fd1d1336a03900b0cbf771cd8"></a>

#### `public inline unsigned long `[`move_back_count`](#classfp_1_1MonteCarloUpdater_1a0afcfe92c1f0f52affb1572521d88df4)`() const` <a id="classfp_1_1MonteCarloUpdater_1a0afcfe92c1f0f52affb1572521d88df4"></a>

#### `public inline unsigned long `[`flip_attempt_count`](#classfp_1_1MonteCarloUpdater_1a1b16f05da5a695e7171c415327b6bf49)`() const` <a id="classfp_1_1MonteCarloUpdater_1a1b16f05da5a695e7171c415327b6bf49"></a>

#### `public inline unsigned long `[`bond_length_flip_rejection_count`](#classfp_1_1MonteCarloUpdater_1a43985749fca7d36119d07c163de7f792)`() const` <a id="classfp_1_1MonteCarloUpdater_1a43985749fca7d36119d07c163de7f792"></a>

#### `public inline unsigned long `[`flip_back_count`](#classfp_1_1MonteCarloUpdater_1ad98d8bef250c2b7c533b6694e8e00d2d)`() const` <a id="classfp_1_1MonteCarloUpdater_1ad98d8bef250c2b7c533b6694e8e00d2d"></a>

# class `fp::Triangulation` <a id="classfp_1_1Triangulation"></a>

Implementation of [Triangulation](#classfp_1_1Triangulation) of closed two dimensional surfaces in 3D See throughout the documentation the sources are referred to by numbers which can be looked up int the bibliography.

BIBLIOGRAPHY:

[1] Guillaume Gueguen, Nicolas Destainville, and Manoel Manghi, ‘Fluctuation Tension and Shape Transition of Vesicles: Renormalisation Calculations and Monte Carlo Simulations’, Soft Matter, 13.36 (2017), 6100–6117 [https://doi.org/10.1039/C7SM01272A](https://doi.org/10.1039/C7SM01272A).

[2] Mark Meyer and others, ‘Discrete Differential-Geometry Operators for Triangulated 2-Manifolds’, in Visualization and Mathematics III, ed. by Hans-Christian Hege and Konrad Polthier, Mathematics and Visualization (Berlin, Heidelberg: Springer, 2003), pp. 35–57 [https://doi.org/10.1007/978-3-662-05105-4_2](https://doi.org/10.1007/978-3-662-05105-4_2).

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Triangulation`](#classfp_1_1Triangulation_1ac0042d491088b1c815667db8b19df168)`() = default` | 
`public inline  explicit `[`Triangulation`](#classfp_1_1Triangulation_1ab21e803940915dca4750bb5bd86cd659)`(Json const & nodes_input,Real verlet_radius_inp)` | 
`public inline  `[`Triangulation`](#classfp_1_1Triangulation_1a758e5f3e3f31aeef799219932b639ded)`(Index n_nodes_iter,Real R_initial_input,Real verlet_radius_inp)` | 
`public inline  `[`Triangulation`](#classfp_1_1Triangulation_1a411d76190690d29b6f7040e8367b95ec)`(Index n_length,Index n_width,Real length,Real width,Real verlet_radius_inp)` | 
`public inline void `[`set_verlet_radius`](#classfp_1_1Triangulation_1a81049b0ca1f364f3b6a7fa498d0a5523)`(Real R)` | 
`public inline void `[`make_verlet_list`](#classfp_1_1Triangulation_1a7a4162ec7ad98f342eeae67ee9451b02)`()` | 
`public inline void `[`translate_all_nodes`](#classfp_1_1Triangulation_1aaef436fe4758c409b21a135b329edc17)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & translation_vector)` | 
`public inline `[`vec3`](#classfp_1_1vec3)`< Real > `[`calculate_mass_center`](#classfp_1_1Triangulation_1ad9111e235944ca8b25fa367366b42718)`() const` | 
`public inline void `[`move_node`](#classfp_1_1Triangulation_1ad8102adbe7dab80cda3209844a939e30)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & displacement_vector)` | 
`public inline void `[`emplace_before`](#classfp_1_1Triangulation_1a11ee6051e9db388def8aaed68b1841d4)`(Index center_node_id,Index anchor_id,Index new_value)` | 
`public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`flip_bond`](#classfp_1_1Triangulation_1aa9d83c27b15acaed240f87aff1dc632a)`(Index node_id,Index nn_id,Real min_bond_length_square,Real max_bond_length_square)` | 
`public inline void `[`unflip_bond`](#classfp_1_1Triangulation_1a5d1ec431a7a0040d7963e4297a80faaa)`(Index node_id,Index nn_id,`[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > const & common_nns)` | 
`public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`flip_bond_unchecked`](#classfp_1_1Triangulation_1a917e72697ef96230bedb8c3d807eea89)`(Index node_id,Index nn_id,Index common_nn_j_m_1,Index common_nn_j_p_1)` | 
`public inline void `[`update_bulk_node_geometry`](#classfp_1_1Triangulation_1a5d5763865ac706a2e800ed306d070d68)`(Index node_id)` | 
`public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`get_two_ring_geometry`](#classfp_1_1Triangulation_1abb7abbede903b6fa3ba0e663d8244074)`(Index node_id) const` | 
`public inline void `[`update_two_ring_geometry`](#classfp_1_1Triangulation_1a1d7b2a1e57f742d1d401eeb09b057beb)`(Index node_id)` | 
`public inline void `[`scale_node_coordinates`](#classfp_1_1Triangulation_1a692685c96cd6a0cdba72b50adf3fb49b)`(Real x_stretch,Real y_stretch,Real z_stretch)` | 
`public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`calculate_diamond_geometry`](#classfp_1_1Triangulation_1ae0ccdcbff605321fb69161045874ba47)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1) const` | 
`public inline void `[`update_diamond_geometry`](#classfp_1_1Triangulation_1a762c6430c00d719a8ea5a4a3e89715a8)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1)` | 
`public inline Index `[`size`](#classfp_1_1Triangulation_1a6622782e18f9333c65cfc2403d8a5bfe)`() const` | 
`public inline const `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#classfp_1_1Triangulation_1a05ed6267e12ac94d05c636b185c55d9c)`(Index idx) const` | 
`public inline const `[`Nodes`](#structfp_1_1Nodes)`< Real, Index > & `[`nodes`](#classfp_1_1Triangulation_1abd33c999e6eb8813e85bafaf923ae9d5)`() const` | 
`public inline Json `[`make_egg_data`](#classfp_1_1Triangulation_1aca161d492a4ba155d41000e382a95555)`() const` | 
`public inline const `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > & `[`global_geometry`](#classfp_1_1Triangulation_1a656105d8a87f41ef617c2c72cddfe393)`() const` | 
`public inline void `[`make_global_geometry`](#classfp_1_1Triangulation_1a1afce8afd92f1b88fb15ce7d9cb31edd)`()` | 
`public inline void `[`update_boundary_node_geometry`](#classfp_1_1Triangulation_1a6ad51f097deab1674fce1800d2f2cf31)`(Index node_id)` | 

## Members

#### `public  `[`Triangulation`](#classfp_1_1Triangulation_1ac0042d491088b1c815667db8b19df168)`() = default` <a id="classfp_1_1Triangulation_1ac0042d491088b1c815667db8b19df168"></a>

#### `public inline  explicit `[`Triangulation`](#classfp_1_1Triangulation_1ab21e803940915dca4750bb5bd86cd659)`(Json const & nodes_input,Real verlet_radius_inp)` <a id="classfp_1_1Triangulation_1ab21e803940915dca4750bb5bd86cd659"></a>

#### `public inline  `[`Triangulation`](#classfp_1_1Triangulation_1a758e5f3e3f31aeef799219932b639ded)`(Index n_nodes_iter,Real R_initial_input,Real verlet_radius_inp)` <a id="classfp_1_1Triangulation_1a758e5f3e3f31aeef799219932b639ded"></a>

#### `public inline  `[`Triangulation`](#classfp_1_1Triangulation_1a411d76190690d29b6f7040e8367b95ec)`(Index n_length,Index n_width,Real length,Real width,Real verlet_radius_inp)` <a id="classfp_1_1Triangulation_1a411d76190690d29b6f7040e8367b95ec"></a>

#### `public inline void `[`set_verlet_radius`](#classfp_1_1Triangulation_1a81049b0ca1f364f3b6a7fa498d0a5523)`(Real R)` <a id="classfp_1_1Triangulation_1a81049b0ca1f364f3b6a7fa498d0a5523"></a>

#### `public inline void `[`make_verlet_list`](#classfp_1_1Triangulation_1a7a4162ec7ad98f342eeae67ee9451b02)`()` <a id="classfp_1_1Triangulation_1a7a4162ec7ad98f342eeae67ee9451b02"></a>

#### `public inline void `[`translate_all_nodes`](#classfp_1_1Triangulation_1aaef436fe4758c409b21a135b329edc17)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & translation_vector)` <a id="classfp_1_1Triangulation_1aaef436fe4758c409b21a135b329edc17"></a>

#### `public inline `[`vec3`](#classfp_1_1vec3)`< Real > `[`calculate_mass_center`](#classfp_1_1Triangulation_1ad9111e235944ca8b25fa367366b42718)`() const` <a id="classfp_1_1Triangulation_1ad9111e235944ca8b25fa367366b42718"></a>

#### `public inline void `[`move_node`](#classfp_1_1Triangulation_1ad8102adbe7dab80cda3209844a939e30)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & displacement_vector)` <a id="classfp_1_1Triangulation_1ad8102adbe7dab80cda3209844a939e30"></a>

#### `public inline void `[`emplace_before`](#classfp_1_1Triangulation_1a11ee6051e9db388def8aaed68b1841d4)`(Index center_node_id,Index anchor_id,Index new_value)` <a id="classfp_1_1Triangulation_1a11ee6051e9db388def8aaed68b1841d4"></a>

#### `public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`flip_bond`](#classfp_1_1Triangulation_1aa9d83c27b15acaed240f87aff1dc632a)`(Index node_id,Index nn_id,Real min_bond_length_square,Real max_bond_length_square)` <a id="classfp_1_1Triangulation_1aa9d83c27b15acaed240f87aff1dc632a"></a>

#### `public inline void `[`unflip_bond`](#classfp_1_1Triangulation_1a5d1ec431a7a0040d7963e4297a80faaa)`(Index node_id,Index nn_id,`[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > const & common_nns)` <a id="classfp_1_1Triangulation_1a5d1ec431a7a0040d7963e4297a80faaa"></a>

#### `public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`flip_bond_unchecked`](#classfp_1_1Triangulation_1a917e72697ef96230bedb8c3d807eea89)`(Index node_id,Index nn_id,Index common_nn_j_m_1,Index common_nn_j_p_1)` <a id="classfp_1_1Triangulation_1a917e72697ef96230bedb8c3d807eea89"></a>

#### `public inline void `[`update_bulk_node_geometry`](#classfp_1_1Triangulation_1a5d5763865ac706a2e800ed306d070d68)`(Index node_id)` <a id="classfp_1_1Triangulation_1a5d5763865ac706a2e800ed306d070d68"></a>

#### `public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`get_two_ring_geometry`](#classfp_1_1Triangulation_1abb7abbede903b6fa3ba0e663d8244074)`(Index node_id) const` <a id="classfp_1_1Triangulation_1abb7abbede903b6fa3ba0e663d8244074"></a>

#### `public inline void `[`update_two_ring_geometry`](#classfp_1_1Triangulation_1a1d7b2a1e57f742d1d401eeb09b057beb)`(Index node_id)` <a id="classfp_1_1Triangulation_1a1d7b2a1e57f742d1d401eeb09b057beb"></a>

#### `public inline void `[`scale_node_coordinates`](#classfp_1_1Triangulation_1a692685c96cd6a0cdba72b50adf3fb49b)`(Real x_stretch,Real y_stretch,Real z_stretch)` <a id="classfp_1_1Triangulation_1a692685c96cd6a0cdba72b50adf3fb49b"></a>

#### `public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`calculate_diamond_geometry`](#classfp_1_1Triangulation_1ae0ccdcbff605321fb69161045874ba47)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1) const` <a id="classfp_1_1Triangulation_1ae0ccdcbff605321fb69161045874ba47"></a>

#### `public inline void `[`update_diamond_geometry`](#classfp_1_1Triangulation_1a762c6430c00d719a8ea5a4a3e89715a8)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1)` <a id="classfp_1_1Triangulation_1a762c6430c00d719a8ea5a4a3e89715a8"></a>

#### `public inline Index `[`size`](#classfp_1_1Triangulation_1a6622782e18f9333c65cfc2403d8a5bfe)`() const` <a id="classfp_1_1Triangulation_1a6622782e18f9333c65cfc2403d8a5bfe"></a>

#### `public inline const `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#classfp_1_1Triangulation_1a05ed6267e12ac94d05c636b185c55d9c)`(Index idx) const` <a id="classfp_1_1Triangulation_1a05ed6267e12ac94d05c636b185c55d9c"></a>

#### `public inline const `[`Nodes`](#structfp_1_1Nodes)`< Real, Index > & `[`nodes`](#classfp_1_1Triangulation_1abd33c999e6eb8813e85bafaf923ae9d5)`() const` <a id="classfp_1_1Triangulation_1abd33c999e6eb8813e85bafaf923ae9d5"></a>

#### `public inline Json `[`make_egg_data`](#classfp_1_1Triangulation_1aca161d492a4ba155d41000e382a95555)`() const` <a id="classfp_1_1Triangulation_1aca161d492a4ba155d41000e382a95555"></a>

#### `public inline const `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > & `[`global_geometry`](#classfp_1_1Triangulation_1a656105d8a87f41ef617c2c72cddfe393)`() const` <a id="classfp_1_1Triangulation_1a656105d8a87f41ef617c2c72cddfe393"></a>

#### `public inline void `[`make_global_geometry`](#classfp_1_1Triangulation_1a1afce8afd92f1b88fb15ce7d9cb31edd)`()` <a id="classfp_1_1Triangulation_1a1afce8afd92f1b88fb15ce7d9cb31edd"></a>

#### `public inline void `[`update_boundary_node_geometry`](#classfp_1_1Triangulation_1a6ad51f097deab1674fce1800d2f2cf31)`(Index node_id)` <a id="classfp_1_1Triangulation_1a6ad51f097deab1674fce1800d2f2cf31"></a>

# class `fp::vec3` <a id="classfp_1_1vec3"></a>

Internal implementation of a 3D vector.

!!! [vec3](#classfp_1_1vec3) does not throw !!! This means that if you ask [vec3](#classfp_1_1vec3) to divide a vector by 0 or more realistically if you normalize a zero length vector [vec3](#classfp_1_1vec3) will not check for the division by zero and will return a nan result! Since [vec3](#classfp_1_1vec3) is used everywhere in flippy, including in very expensive calculations, I decided to omit the security check for the sake of speed.

To keep the external dependencies low, flippy implements it's own 3D vector class with basic functionality like dot product and cross product

Example: 
```cpp
 {c++}
fp::vec3<double> v1{1,0,0};
fp::vec3<double> v2{0,0,1};

 assert(v1.dot(v2)==0);
 assert(v1.cross(v2).norm()==1);
 assert(((v1-v2)==fp::vec3<double>{1.,0.,-1.}));
```

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Real `[`x`](#classfp_1_1vec3_1ae5ce71c3ddb550e4e040950462e5b5d4) | 
`public Real `[`y`](#classfp_1_1vec3_1a9d726ab99a57c65998f22bcdd12227cf) | 
`public Real `[`z`](#classfp_1_1vec3_1a5e845f97a31bd5f821a0e4f92ca4c4b3) | 
`public inline void `[`add`](#classfp_1_1vec3_1ab7964ed013305de8ec59574cff83fa50)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & v)` | 
`public inline void `[`subtract`](#classfp_1_1vec3_1a61388588fcc141bd691b0c1c25e201a2)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & v)` | 
`public inline void `[`scale`](#classfp_1_1vec3_1ab50f5353d9f81d47a0a5b87efc7ad056)`(Real s)` | 
`public inline Real `[`dot`](#classfp_1_1vec3_1a3097ff5c62f8bb0da1c5e87fb9384da9)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & v) const` | 
`public inline constexpr std::size_t `[`size`](#classfp_1_1vec3_1a19f1aaf1e61b599d434aaa89e0e58351)`() const` | 
`public inline `[`vec3`](#classfp_1_1vec3)`< Real > `[`cross`](#classfp_1_1vec3_1a588350d6eedd76bd79bc81088d69a86c)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & other) const` | 
`public inline Real `[`norm`](#classfp_1_1vec3_1a8568d337f067bd43b63508174f047df2)`() const` | 
`public inline Real `[`norm_square`](#classfp_1_1vec3_1a8f4f85470de85d92876fe2c93ea0f425)`() const` | 
`public inline `[`vec3`](#classfp_1_1vec3)`< Real > const  & `[`normalize`](#classfp_1_1vec3_1a8d2ed100795498949c73e937fe05c125)`()` | 
`public bool `[`operator==`](#classfp_1_1vec3_1aa367e797c70bc3efd3808c492b42a7cf)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & other) const = default` | 
`public template<>`  <br/>`inline requires std::is_integral_v< Index > Real & `[`operator[]`](#classfp_1_1vec3_1ac5b9e3c98668baa66a239eef417c5bc4)`(Index idx)` | 
`public template<>`  <br/>`inline requires std::is_integral_v< Index > const Real & `[`operator[]`](#classfp_1_1vec3_1a2f66833f99b282b95b2a5b530fc6cd9f)`(Index idx) const` | 

## Members

#### `public Real `[`x`](#classfp_1_1vec3_1ae5ce71c3ddb550e4e040950462e5b5d4) <a id="classfp_1_1vec3_1ae5ce71c3ddb550e4e040950462e5b5d4"></a>

#### `public Real `[`y`](#classfp_1_1vec3_1a9d726ab99a57c65998f22bcdd12227cf) <a id="classfp_1_1vec3_1a9d726ab99a57c65998f22bcdd12227cf"></a>

#### `public Real `[`z`](#classfp_1_1vec3_1a5e845f97a31bd5f821a0e4f92ca4c4b3) <a id="classfp_1_1vec3_1a5e845f97a31bd5f821a0e4f92ca4c4b3"></a>

#### `public inline void `[`add`](#classfp_1_1vec3_1ab7964ed013305de8ec59574cff83fa50)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & v)` <a id="classfp_1_1vec3_1ab7964ed013305de8ec59574cff83fa50"></a>

#### `public inline void `[`subtract`](#classfp_1_1vec3_1a61388588fcc141bd691b0c1c25e201a2)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & v)` <a id="classfp_1_1vec3_1a61388588fcc141bd691b0c1c25e201a2"></a>

#### `public inline void `[`scale`](#classfp_1_1vec3_1ab50f5353d9f81d47a0a5b87efc7ad056)`(Real s)` <a id="classfp_1_1vec3_1ab50f5353d9f81d47a0a5b87efc7ad056"></a>

#### `public inline Real `[`dot`](#classfp_1_1vec3_1a3097ff5c62f8bb0da1c5e87fb9384da9)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & v) const` <a id="classfp_1_1vec3_1a3097ff5c62f8bb0da1c5e87fb9384da9"></a>

#### `public inline constexpr std::size_t `[`size`](#classfp_1_1vec3_1a19f1aaf1e61b599d434aaa89e0e58351)`() const` <a id="classfp_1_1vec3_1a19f1aaf1e61b599d434aaa89e0e58351"></a>

#### `public inline `[`vec3`](#classfp_1_1vec3)`< Real > `[`cross`](#classfp_1_1vec3_1a588350d6eedd76bd79bc81088d69a86c)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & other) const` <a id="classfp_1_1vec3_1a588350d6eedd76bd79bc81088d69a86c"></a>

#### `public inline Real `[`norm`](#classfp_1_1vec3_1a8568d337f067bd43b63508174f047df2)`() const` <a id="classfp_1_1vec3_1a8568d337f067bd43b63508174f047df2"></a>

#### `public inline Real `[`norm_square`](#classfp_1_1vec3_1a8f4f85470de85d92876fe2c93ea0f425)`() const` <a id="classfp_1_1vec3_1a8f4f85470de85d92876fe2c93ea0f425"></a>

#### `public inline `[`vec3`](#classfp_1_1vec3)`< Real > const  & `[`normalize`](#classfp_1_1vec3_1a8d2ed100795498949c73e937fe05c125)`()` <a id="classfp_1_1vec3_1a8d2ed100795498949c73e937fe05c125"></a>

#### `public bool `[`operator==`](#classfp_1_1vec3_1aa367e797c70bc3efd3808c492b42a7cf)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & other) const = default` <a id="classfp_1_1vec3_1aa367e797c70bc3efd3808c492b42a7cf"></a>

#### `public template<>`  <br/>`inline requires std::is_integral_v< Index > Real & `[`operator[]`](#classfp_1_1vec3_1ac5b9e3c98668baa66a239eef417c5bc4)`(Index idx)` <a id="classfp_1_1vec3_1ac5b9e3c98668baa66a239eef417c5bc4"></a>

#### `public template<>`  <br/>`inline requires std::is_integral_v< Index > const Real & `[`operator[]`](#classfp_1_1vec3_1a2f66833f99b282b95b2a5b530fc6cd9f)`(Index idx) const` <a id="classfp_1_1vec3_1a2f66833f99b282b95b2a5b530fc6cd9f"></a>

# struct `fp::Node` <a id="structfp_1_1Node"></a>

This is a DUMB DATA STRUCTURE, meaning that it is not responsible for the coherence of the data that it contains. I.e. it will never check if the curvature is the norm of the curvature vector or if the nn_ids and nn_distances are in the correct order. However it does check the data for consistency. It will match the length of nn_ids and nn_distances. And pop and add both of them together.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Index `[`id`](#structfp_1_1Node_1a4743d523ce7d4e1ea613d685af1da9be) | a number between 0 and max number of nodes - 1
`public Real `[`area`](#structfp_1_1Node_1a740dc7b51916c9ac29674b7c6dae5dbc) | voronoi area associated to the node
`public Real `[`volume`](#structfp_1_1Node_1ae0618b10496535a019b5a99cdc721dca) | if the node is part of a closed surface triangulation, then the `volume` gives the volume of the tetrahedron connected to each voronoi cell sub-triangle and the center of the lab coordinate system as defined in [1]. This means that the volume of an individual node does not have a proper physical interpretation. Only the sum of all node volumes, which is given by the triangulation is interpretable as a physical volume of an object.
`public Real `[`unit_bending_energy`](#structfp_1_1Node_1a65a475a50241308f3dd99313c2760f26) | unit_bending energy corresponds to the Helfrich bending energy with bending rigidity 1 
`public `[`vec3`](#classfp_1_1vec3)`< Real > `[`pos`](#structfp_1_1Node_1a10be91bc755ce112845d1f0a0b96c976) | position of the node in the lab frame
`public `[`vec3`](#classfp_1_1vec3)`< Real > `[`curvature_vec`](#structfp_1_1Node_1a2b801251ab545ad8d931d09583920537) | curvature vector of the node as defined in [1]
`public std::vector< Index > `[`nn_ids`](#structfp_1_1Node_1ae2e0c5a97ae4f47cff41a692ac6ce79a) | nn_ids contains the ids of nodes that are connected to this node
`public std::vector< `[`vec3`](#classfp_1_1vec3)`< Real > > `[`nn_distances`](#structfp_1_1Node_1a7d7b5f362addd1bb5249f573b16d0a90) | distance vectors pointing from the node to it's next neighbours.
`public std::vector< Index > `[`verlet_list`](#structfp_1_1Node_1aff4450fcb2eb2524fcb0c9025b69bc6a) | Verlet list contains the ids of nodes that are close to this node.
`public inline void `[`pop_nn`](#structfp_1_1Node_1acf3d0a7d0c7425beb820fb453c240ed3)`(Index to_pop_nn_id)` | 
`public inline auto `[`find_nns_loc_pointer`](#structfp_1_1Node_1a469f3b90006faf7ee4304eee9629ceac)`(Index to_pop_nn_id)` | 
`public inline void `[`emplace_nn_id`](#structfp_1_1Node_1aefc063b2ef6645bfea2e258260a5236a)`(Index to_emplace_nn_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & to_emplace_nn_pos,Index loc_idx)` | 
`public inline `[`vec3`](#classfp_1_1vec3)`< Real > const  & `[`get_distance_vector_to`](#structfp_1_1Node_1ae1a4f81ce5ce30d98c5baa38375d752e)`(Index nn_id) const` | 
`public bool `[`operator==`](#structfp_1_1Node_1a8bc7daf80f3048d114e9adfe442c5069)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & other_node) const = default` | 

## Members

#### `public Index `[`id`](#structfp_1_1Node_1a4743d523ce7d4e1ea613d685af1da9be) <a id="structfp_1_1Node_1a4743d523ce7d4e1ea613d685af1da9be"></a>

a number between 0 and max number of nodes - 1

#### `public Real `[`area`](#structfp_1_1Node_1a740dc7b51916c9ac29674b7c6dae5dbc) <a id="structfp_1_1Node_1a740dc7b51916c9ac29674b7c6dae5dbc"></a>

voronoi area associated to the node

#### `public Real `[`volume`](#structfp_1_1Node_1ae0618b10496535a019b5a99cdc721dca) <a id="structfp_1_1Node_1ae0618b10496535a019b5a99cdc721dca"></a>

if the node is part of a closed surface triangulation, then the `volume` gives the volume of the tetrahedron connected to each voronoi cell sub-triangle and the center of the lab coordinate system as defined in [1]. This means that the volume of an individual node does not have a proper physical interpretation. Only the sum of all node volumes, which is given by the triangulation is interpretable as a physical volume of an object.

#### `public Real `[`unit_bending_energy`](#structfp_1_1Node_1a65a475a50241308f3dd99313c2760f26) <a id="structfp_1_1Node_1a65a475a50241308f3dd99313c2760f26"></a>

unit_bending energy corresponds to the Helfrich bending energy with bending rigidity 1 
$$
\mathrm{unit\_bending\_energy} = \frac{1}{2} A_{\mathrm{node}} (2 H_{node})^2
$$
 where $ H_{node} $ is the mean curvature of the node given by: 
$$
H_{node}^2 = \frac{\vec{K}_{node}}{2A_{node}} \cdot \frac{\vec{K}_{node}}{2A_{node}}
$$
, with $ \vec{K} $ denoting the `curvature_vector` member of the node

#### `public `[`vec3`](#classfp_1_1vec3)`< Real > `[`pos`](#structfp_1_1Node_1a10be91bc755ce112845d1f0a0b96c976) <a id="structfp_1_1Node_1a10be91bc755ce112845d1f0a0b96c976"></a>

position of the node in the lab frame

#### `public `[`vec3`](#classfp_1_1vec3)`< Real > `[`curvature_vec`](#structfp_1_1Node_1a2b801251ab545ad8d931d09583920537) <a id="structfp_1_1Node_1a2b801251ab545ad8d931d09583920537"></a>

curvature vector of the node as defined in [1]

#### `public std::vector< Index > `[`nn_ids`](#structfp_1_1Node_1ae2e0c5a97ae4f47cff41a692ac6ce79a) <a id="structfp_1_1Node_1ae2e0c5a97ae4f47cff41a692ac6ce79a"></a>

nn_ids contains the ids of nodes that are connected to this node

#### `public std::vector< `[`vec3`](#classfp_1_1vec3)`< Real > > `[`nn_distances`](#structfp_1_1Node_1a7d7b5f362addd1bb5249f573b16d0a90) <a id="structfp_1_1Node_1a7d7b5f362addd1bb5249f573b16d0a90"></a>

distance vectors pointing from the node to it's next neighbours.

#### `public std::vector< Index > `[`verlet_list`](#structfp_1_1Node_1aff4450fcb2eb2524fcb0c9025b69bc6a) <a id="structfp_1_1Node_1aff4450fcb2eb2524fcb0c9025b69bc6a"></a>

Verlet list contains the ids of nodes that are close to this node.

#### `public inline void `[`pop_nn`](#structfp_1_1Node_1acf3d0a7d0c7425beb820fb453c240ed3)`(Index to_pop_nn_id)` <a id="structfp_1_1Node_1acf3d0a7d0c7425beb820fb453c240ed3"></a>

#### `public inline auto `[`find_nns_loc_pointer`](#structfp_1_1Node_1a469f3b90006faf7ee4304eee9629ceac)`(Index to_pop_nn_id)` <a id="structfp_1_1Node_1a469f3b90006faf7ee4304eee9629ceac"></a>

#### `public inline void `[`emplace_nn_id`](#structfp_1_1Node_1aefc063b2ef6645bfea2e258260a5236a)`(Index to_emplace_nn_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & to_emplace_nn_pos,Index loc_idx)` <a id="structfp_1_1Node_1aefc063b2ef6645bfea2e258260a5236a"></a>

#### `public inline `[`vec3`](#classfp_1_1vec3)`< Real > const  & `[`get_distance_vector_to`](#structfp_1_1Node_1ae1a4f81ce5ce30d98c5baa38375d752e)`(Index nn_id) const` <a id="structfp_1_1Node_1ae1a4f81ce5ce30d98c5baa38375d752e"></a>

#### `public bool `[`operator==`](#structfp_1_1Node_1a8bc7daf80f3048d114e9adfe442c5069)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & other_node) const = default` <a id="structfp_1_1Node_1a8bc7daf80f3048d114e9adfe442c5069"></a>

# struct `fp::Nodes` <a id="structfp_1_1Nodes"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > > `[`data`](#structfp_1_1Nodes_1af791310b96e308cbf01b4b76143de337) | 
`public  `[`Nodes`](#structfp_1_1Nodes_1ab29b1bbd7bae02bdda2a0a94581235bb)`() = default` | 
`public inline  explicit `[`Nodes`](#structfp_1_1Nodes_1ac9b3f836a462f04a32ca521d474a2f2a)`(std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index >> data_inp)` | 
`public inline  explicit `[`Nodes`](#structfp_1_1Nodes_1aeab72aa27fd66417ac8d5d0c9d000be6)`(Json const & node_dict)` | 
`public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::iterator `[`begin`](#structfp_1_1Nodes_1a03cd2b7ca85a7b12e82416a371371a68)`()` | 
`public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::const_iterator `[`begin`](#structfp_1_1Nodes_1ae20b9f8d46199aa125c84cf89b13141d)`() const` | 
`public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::iterator `[`end`](#structfp_1_1Nodes_1a91397ce47662d0a9aeaae325b39830bb)`()` | 
`public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::const_iterator `[`end`](#structfp_1_1Nodes_1a9020c72d9450803bfd7fefc0586cd96a)`() const` | 
`public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`pos`](#structfp_1_1Nodes_1a09431ffbdedd951953f1900b255139e0)`(Index node_id) const` | 
`public inline void `[`set_pos`](#structfp_1_1Nodes_1ad441e229389a483f2184c9f3ef0647f4)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & new_pos)` | 
`public inline void `[`set_pos`](#structfp_1_1Nodes_1ab0d598ecd535f690a99d81dd4e717d1e)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && new_pos)` | 
`public inline void `[`displace`](#structfp_1_1Nodes_1a3e69338285ca7ea8fc5403257056c771)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real >const & displ)` | 
`public inline void `[`displace`](#structfp_1_1Nodes_1a634e188045ee2c254e096f34e33da5ba)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && displ)` | 
`public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`curvature_vec`](#structfp_1_1Nodes_1ae35b5195340d0c2588c146ae94939c09)`(Index node_id) const` | 
`public inline void `[`set_curvature_vec`](#structfp_1_1Nodes_1a563539f00c190fb8fd9fedd6a27bc769)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & new_cv)` | 
`public inline void `[`set_curvature_vec`](#structfp_1_1Nodes_1a535f08dde803985251f08b7f02fa043a)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && new_cv)` | 
`public inline Real `[`area`](#structfp_1_1Nodes_1ab863d48ecbce98b85747961bbaae82a9)`(Index node_id) const` | 
`public inline void `[`set_area`](#structfp_1_1Nodes_1ac77577ce16f2b8ff1feceb217c6853e1)`(Index node_id,Real new_area)` | 
`public inline Real `[`volume`](#structfp_1_1Nodes_1a0d791117fddd2490c8223a74de6f9109)`(Index node_id) const` | 
`public inline void `[`set_volume`](#structfp_1_1Nodes_1a4431ab5e1cf3dbc768558ae5b9132bef)`(Index node_id,Real new_volume)` | 
`public inline Real `[`unit_bending_energy`](#structfp_1_1Nodes_1ab65c2e5dd4f3b43b2445b62c400107e9)`(Index node_id) const` | 
`public inline void `[`set_unit_bending_energy`](#structfp_1_1Nodes_1a3e0a579cae0746fc412180b0897b20ca)`(Index node_id,Real new_sce)` | 
`public inline const auto & `[`nn_ids`](#structfp_1_1Nodes_1a9d4da2aa1a9dcb431709af37281f0f2b)`(Index node_id) const` | 
`public inline void `[`set_nn_ids`](#structfp_1_1Nodes_1a8aa1bcb4a83a714a2abeaaae500a949a)`(Index node_id,std::vector< Index >const & new_nn_ids)` | 
`public inline Index `[`nn_id`](#structfp_1_1Nodes_1a65c0fd75105d0110c204b2b9c2af5640)`(Index node_id,Index loc_nn_index) const` | 
`public inline void `[`set_nn_id`](#structfp_1_1Nodes_1a14a196ade9731f70eeed6446b32854ca)`(Index node_id,Index loc_nn_index,Index nn_id)` | 
`public inline void `[`emplace_nn_id`](#structfp_1_1Nodes_1ab734722953f4615191c6d3aeab81781a)`(Index node_id,Index to_emplace_nn_id,Index loc_idx)` | 
`public inline const auto & `[`nn_distances`](#structfp_1_1Nodes_1af806e5159511136f5be212a6846aaf4a)`(Index node_id) const` | 
`public inline const auto & `[`get_nn_distance_vector_between`](#structfp_1_1Nodes_1a1744bd7c5aa9bb7d5723bc90a857f3ab)`(Index node_id,Index nn_id) const` | 
`public inline void `[`set_nn_distance`](#structfp_1_1Nodes_1a0019211410eea70cd8a4eecad4498992)`(Index node_id,Index loc_nn_index,`[`vec3`](#classfp_1_1vec3)`< Real > && dist)` | 
`public inline void `[`set_nn_distance`](#structfp_1_1Nodes_1a7152c3eab97faef371f717aa1f144a5b)`(Index node_id,Index loc_nn_index,`[`vec3`](#classfp_1_1vec3)`< Real > const & dist)` | 
`public inline Index `[`size`](#structfp_1_1Nodes_1a00b3ff9ae4af9a804478d246a0c8c7a1)`() const` | 
`public inline `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#structfp_1_1Nodes_1ab9f8850b059afc8a412051ffa28fa666)`(Index idx)` | 
`public inline const `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#structfp_1_1Nodes_1ad4cc1e20e6e5eca7dc0b2a7bcceb515a)`(Index idx) const` | 
`public inline Json `[`make_data`](#structfp_1_1Nodes_1aa9d0a78ec3fc2f687a3731662619ab44)`() const` | 

## Members

#### `public std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > > `[`data`](#structfp_1_1Nodes_1af791310b96e308cbf01b4b76143de337) <a id="structfp_1_1Nodes_1af791310b96e308cbf01b4b76143de337"></a>

#### `public  `[`Nodes`](#structfp_1_1Nodes_1ab29b1bbd7bae02bdda2a0a94581235bb)`() = default` <a id="structfp_1_1Nodes_1ab29b1bbd7bae02bdda2a0a94581235bb"></a>

#### `public inline  explicit `[`Nodes`](#structfp_1_1Nodes_1ac9b3f836a462f04a32ca521d474a2f2a)`(std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index >> data_inp)` <a id="structfp_1_1Nodes_1ac9b3f836a462f04a32ca521d474a2f2a"></a>

#### `public inline  explicit `[`Nodes`](#structfp_1_1Nodes_1aeab72aa27fd66417ac8d5d0c9d000be6)`(Json const & node_dict)` <a id="structfp_1_1Nodes_1aeab72aa27fd66417ac8d5d0c9d000be6"></a>

#### `public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::iterator `[`begin`](#structfp_1_1Nodes_1a03cd2b7ca85a7b12e82416a371371a68)`()` <a id="structfp_1_1Nodes_1a03cd2b7ca85a7b12e82416a371371a68"></a>

#### `public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::const_iterator `[`begin`](#structfp_1_1Nodes_1ae20b9f8d46199aa125c84cf89b13141d)`() const` <a id="structfp_1_1Nodes_1ae20b9f8d46199aa125c84cf89b13141d"></a>

#### `public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::iterator `[`end`](#structfp_1_1Nodes_1a91397ce47662d0a9aeaae325b39830bb)`()` <a id="structfp_1_1Nodes_1a91397ce47662d0a9aeaae325b39830bb"></a>

#### `public inline std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index > >::const_iterator `[`end`](#structfp_1_1Nodes_1a9020c72d9450803bfd7fefc0586cd96a)`() const` <a id="structfp_1_1Nodes_1a9020c72d9450803bfd7fefc0586cd96a"></a>

#### `public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`pos`](#structfp_1_1Nodes_1a09431ffbdedd951953f1900b255139e0)`(Index node_id) const` <a id="structfp_1_1Nodes_1a09431ffbdedd951953f1900b255139e0"></a>

#### `public inline void `[`set_pos`](#structfp_1_1Nodes_1ad441e229389a483f2184c9f3ef0647f4)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & new_pos)` <a id="structfp_1_1Nodes_1ad441e229389a483f2184c9f3ef0647f4"></a>

#### `public inline void `[`set_pos`](#structfp_1_1Nodes_1ab0d598ecd535f690a99d81dd4e717d1e)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && new_pos)` <a id="structfp_1_1Nodes_1ab0d598ecd535f690a99d81dd4e717d1e"></a>

#### `public inline void `[`displace`](#structfp_1_1Nodes_1a3e69338285ca7ea8fc5403257056c771)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real >const & displ)` <a id="structfp_1_1Nodes_1a3e69338285ca7ea8fc5403257056c771"></a>

#### `public inline void `[`displace`](#structfp_1_1Nodes_1a634e188045ee2c254e096f34e33da5ba)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && displ)` <a id="structfp_1_1Nodes_1a634e188045ee2c254e096f34e33da5ba"></a>

#### `public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`curvature_vec`](#structfp_1_1Nodes_1ae35b5195340d0c2588c146ae94939c09)`(Index node_id) const` <a id="structfp_1_1Nodes_1ae35b5195340d0c2588c146ae94939c09"></a>

#### `public inline void `[`set_curvature_vec`](#structfp_1_1Nodes_1a563539f00c190fb8fd9fedd6a27bc769)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & new_cv)` <a id="structfp_1_1Nodes_1a563539f00c190fb8fd9fedd6a27bc769"></a>

#### `public inline void `[`set_curvature_vec`](#structfp_1_1Nodes_1a535f08dde803985251f08b7f02fa043a)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > && new_cv)` <a id="structfp_1_1Nodes_1a535f08dde803985251f08b7f02fa043a"></a>

#### `public inline Real `[`area`](#structfp_1_1Nodes_1ab863d48ecbce98b85747961bbaae82a9)`(Index node_id) const` <a id="structfp_1_1Nodes_1ab863d48ecbce98b85747961bbaae82a9"></a>

#### `public inline void `[`set_area`](#structfp_1_1Nodes_1ac77577ce16f2b8ff1feceb217c6853e1)`(Index node_id,Real new_area)` <a id="structfp_1_1Nodes_1ac77577ce16f2b8ff1feceb217c6853e1"></a>

#### `public inline Real `[`volume`](#structfp_1_1Nodes_1a0d791117fddd2490c8223a74de6f9109)`(Index node_id) const` <a id="structfp_1_1Nodes_1a0d791117fddd2490c8223a74de6f9109"></a>

#### `public inline void `[`set_volume`](#structfp_1_1Nodes_1a4431ab5e1cf3dbc768558ae5b9132bef)`(Index node_id,Real new_volume)` <a id="structfp_1_1Nodes_1a4431ab5e1cf3dbc768558ae5b9132bef"></a>

#### `public inline Real `[`unit_bending_energy`](#structfp_1_1Nodes_1ab65c2e5dd4f3b43b2445b62c400107e9)`(Index node_id) const` <a id="structfp_1_1Nodes_1ab65c2e5dd4f3b43b2445b62c400107e9"></a>

#### `public inline void `[`set_unit_bending_energy`](#structfp_1_1Nodes_1a3e0a579cae0746fc412180b0897b20ca)`(Index node_id,Real new_sce)` <a id="structfp_1_1Nodes_1a3e0a579cae0746fc412180b0897b20ca"></a>

#### `public inline const auto & `[`nn_ids`](#structfp_1_1Nodes_1a9d4da2aa1a9dcb431709af37281f0f2b)`(Index node_id) const` <a id="structfp_1_1Nodes_1a9d4da2aa1a9dcb431709af37281f0f2b"></a>

#### `public inline void `[`set_nn_ids`](#structfp_1_1Nodes_1a8aa1bcb4a83a714a2abeaaae500a949a)`(Index node_id,std::vector< Index >const & new_nn_ids)` <a id="structfp_1_1Nodes_1a8aa1bcb4a83a714a2abeaaae500a949a"></a>

#### `public inline Index `[`nn_id`](#structfp_1_1Nodes_1a65c0fd75105d0110c204b2b9c2af5640)`(Index node_id,Index loc_nn_index) const` <a id="structfp_1_1Nodes_1a65c0fd75105d0110c204b2b9c2af5640"></a>

#### `public inline void `[`set_nn_id`](#structfp_1_1Nodes_1a14a196ade9731f70eeed6446b32854ca)`(Index node_id,Index loc_nn_index,Index nn_id)` <a id="structfp_1_1Nodes_1a14a196ade9731f70eeed6446b32854ca"></a>

#### `public inline void `[`emplace_nn_id`](#structfp_1_1Nodes_1ab734722953f4615191c6d3aeab81781a)`(Index node_id,Index to_emplace_nn_id,Index loc_idx)` <a id="structfp_1_1Nodes_1ab734722953f4615191c6d3aeab81781a"></a>

#### `public inline const auto & `[`nn_distances`](#structfp_1_1Nodes_1af806e5159511136f5be212a6846aaf4a)`(Index node_id) const` <a id="structfp_1_1Nodes_1af806e5159511136f5be212a6846aaf4a"></a>

#### `public inline const auto & `[`get_nn_distance_vector_between`](#structfp_1_1Nodes_1a1744bd7c5aa9bb7d5723bc90a857f3ab)`(Index node_id,Index nn_id) const` <a id="structfp_1_1Nodes_1a1744bd7c5aa9bb7d5723bc90a857f3ab"></a>

#### `public inline void `[`set_nn_distance`](#structfp_1_1Nodes_1a0019211410eea70cd8a4eecad4498992)`(Index node_id,Index loc_nn_index,`[`vec3`](#classfp_1_1vec3)`< Real > && dist)` <a id="structfp_1_1Nodes_1a0019211410eea70cd8a4eecad4498992"></a>

#### `public inline void `[`set_nn_distance`](#structfp_1_1Nodes_1a7152c3eab97faef371f717aa1f144a5b)`(Index node_id,Index loc_nn_index,`[`vec3`](#classfp_1_1vec3)`< Real > const & dist)` <a id="structfp_1_1Nodes_1a7152c3eab97faef371f717aa1f144a5b"></a>

#### `public inline Index `[`size`](#structfp_1_1Nodes_1a00b3ff9ae4af9a804478d246a0c8c7a1)`() const` <a id="structfp_1_1Nodes_1a00b3ff9ae4af9a804478d246a0c8c7a1"></a>

#### `public inline `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#structfp_1_1Nodes_1ab9f8850b059afc8a412051ffa28fa666)`(Index idx)` <a id="structfp_1_1Nodes_1ab9f8850b059afc8a412051ffa28fa666"></a>

#### `public inline const `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#structfp_1_1Nodes_1ad4cc1e20e6e5eca7dc0b2a7bcceb515a)`(Index idx) const` <a id="structfp_1_1Nodes_1ad4cc1e20e6e5eca7dc0b2a7bcceb515a"></a>

#### `public inline Json `[`make_data`](#structfp_1_1Nodes_1aa9d0a78ec3fc2f687a3731662619ab44)`() const` <a id="structfp_1_1Nodes_1aa9d0a78ec3fc2f687a3731662619ab44"></a>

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
`public bool `[`flipped`](#structfp_1_1BondFlipData_1a7723f26e8083b2d90c3e13e2dde08245) | 
`public Index `[`common_nn_0`](#structfp_1_1BondFlipData_1af28b1b0fb90fcd3bf5a0363bf89569a9) | 
`public Index `[`common_nn_1`](#structfp_1_1BondFlipData_1a5792fe8f43d65f6aba3d0acd22dabf57) | 

## Members

#### `public bool `[`flipped`](#structfp_1_1BondFlipData_1a7723f26e8083b2d90c3e13e2dde08245) <a id="structfp_1_1BondFlipData_1a7723f26e8083b2d90c3e13e2dde08245"></a>

#### `public Index `[`common_nn_0`](#structfp_1_1BondFlipData_1af28b1b0fb90fcd3bf5a0363bf89569a9) <a id="structfp_1_1BondFlipData_1af28b1b0fb90fcd3bf5a0363bf89569a9"></a>

#### `public Index `[`common_nn_1`](#structfp_1_1BondFlipData_1a5792fe8f43d65f6aba3d0acd22dabf57) <a id="structfp_1_1BondFlipData_1a5792fe8f43d65f6aba3d0acd22dabf57"></a>

# struct `fp::Neighbors` <a id="structfp_1_1Neighbors"></a>

A helper struct; makes addition and subtraction on a ring easier.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Index `[`j_m_1`](#structfp_1_1Neighbors_1a78c69e6e87ac732d788d662274eeb492) | 
`public Index `[`j_p_1`](#structfp_1_1Neighbors_1a089ec17c7edaa1ed1fad07f703ee8368) | 

## Members

#### `public Index `[`j_m_1`](#structfp_1_1Neighbors_1a78c69e6e87ac732d788d662274eeb492) <a id="structfp_1_1Neighbors_1a78c69e6e87ac732d788d662274eeb492"></a>

#### `public Index `[`j_p_1`](#structfp_1_1Neighbors_1a089ec17c7edaa1ed1fad07f703ee8368) <a id="structfp_1_1Neighbors_1a089ec17c7edaa1ed1fad07f703ee8368"></a>

# struct `fp::Geometry` <a id="structfp_1_1Geometry"></a>

A helper struct (template) that is used by the triangulation to pass data around in one convenient package.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Real `[`area`](#structfp_1_1Geometry_1a261444235eb423476167d8185b59cd67) | 
`public Real `[`volume`](#structfp_1_1Geometry_1a04eb3d9d41651703001ab4601a1fd353) | 
`public Real `[`unit_bending_energy`](#structfp_1_1Geometry_1a8ae88ad31c5e8ad04e949d508d3023e8) | 
`public inline  `[`Geometry`](#structfp_1_1Geometry_1a6bababab0cc9d995cd9d52dfc87442a0)`()` | 
`public inline  explicit `[`Geometry`](#structfp_1_1Geometry_1a6627a3e6e7ec703d8db7c756464aed8e)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` | 
`public inline  `[`Geometry`](#structfp_1_1Geometry_1a2c84ea40f4dec6a64541e9d4aaa9eda3)`(Real area_inp,Real volume_inp,Real unit_bending_energy_inp)` | 
`public inline void `[`operator+=`](#structfp_1_1Geometry_1af64274f242f134f791bb381ce1419753)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` | 

## Members

#### `public Real `[`area`](#structfp_1_1Geometry_1a261444235eb423476167d8185b59cd67) <a id="structfp_1_1Geometry_1a261444235eb423476167d8185b59cd67"></a>

#### `public Real `[`volume`](#structfp_1_1Geometry_1a04eb3d9d41651703001ab4601a1fd353) <a id="structfp_1_1Geometry_1a04eb3d9d41651703001ab4601a1fd353"></a>

#### `public Real `[`unit_bending_energy`](#structfp_1_1Geometry_1a8ae88ad31c5e8ad04e949d508d3023e8) <a id="structfp_1_1Geometry_1a8ae88ad31c5e8ad04e949d508d3023e8"></a>

#### `public inline  `[`Geometry`](#structfp_1_1Geometry_1a6bababab0cc9d995cd9d52dfc87442a0)`()` <a id="structfp_1_1Geometry_1a6bababab0cc9d995cd9d52dfc87442a0"></a>

#### `public inline  explicit `[`Geometry`](#structfp_1_1Geometry_1a6627a3e6e7ec703d8db7c756464aed8e)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` <a id="structfp_1_1Geometry_1a6627a3e6e7ec703d8db7c756464aed8e"></a>

#### `public inline  `[`Geometry`](#structfp_1_1Geometry_1a2c84ea40f4dec6a64541e9d4aaa9eda3)`(Real area_inp,Real volume_inp,Real unit_bending_energy_inp)` <a id="structfp_1_1Geometry_1a2c84ea40f4dec6a64541e9d4aaa9eda3"></a>

#### `public inline void `[`operator+=`](#structfp_1_1Geometry_1af64274f242f134f791bb381ce1419753)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` <a id="structfp_1_1Geometry_1af64274f242f134f791bb381ce1419753"></a>

# namespace `fp::implementation` <a id="namespacefp_1_1implementation"></a>

The API stability of the functions in the implementation namespace is not guaranteed! Functions that are part of the implementation namespace are not part of the public facing API and are not intended fot the end-user. Since flippy is a headers only library this could not be hidden in source files.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`fp::implementation::IcosahedronSubTriangulation`](#classfp_1_1implementation_1_1IcosahedronSubTriangulation) | 
`class `[`fp::implementation::PlanarTriangulation`](#classfp_1_1implementation_1_1PlanarTriangulation) | 
`struct `[`fp::implementation::SimpleNodeData`](#structfp_1_1implementation_1_1SimpleNodeData) | 

# class `fp::implementation::IcosahedronSubTriangulation` <a id="classfp_1_1implementation_1_1IcosahedronSubTriangulation"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`enum `[`TriangleRegion`](#classfp_1_1implementation_1_1IcosahedronSubTriangulation_1aec27571e107f281ef38870f8db6380ac) | 

## Members

#### `enum `[`TriangleRegion`](#classfp_1_1implementation_1_1IcosahedronSubTriangulation_1aec27571e107f281ef38870f8db6380ac) <a id="classfp_1_1implementation_1_1IcosahedronSubTriangulation_1aec27571e107f281ef38870f8db6380ac"></a>

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
TOP_CORNER            | 
BOTTOM_LEFT_CORNER            | 
BOTTOM_RIGHT_CORNER            | 
LEFT_EDGE            | 
BOTTOM_EDGE            | 
DIAGONAL_EDGE            | 
BULK            | 

# class `fp::implementation::PlanarTriangulation` <a id="classfp_1_1implementation_1_1PlanarTriangulation"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::vector< std::vector< Index > > `[`nn_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1ae110bebb2fe410b09283148cc646a16f) | 
`public std::vector< bool > `[`is_bulk`](#classfp_1_1implementation_1_1PlanarTriangulation_1a87c1bb5e3859339128aca05356885a9d) | 
`public inline Index `[`ij_to_id`](#classfp_1_1implementation_1_1PlanarTriangulation_1a4d016eed51e5f5c94574be0487d3e73d)`(Index i,Index j)` | 
`public inline Index `[`id_to_i`](#classfp_1_1implementation_1_1PlanarTriangulation_1a867781f34ed2761b60f527b277b2903d)`(Index id)` | 
`public inline Index `[`id_to_j`](#classfp_1_1implementation_1_1PlanarTriangulation_1a2d38503ffb0dbbd7c873e716c81e962d)`(Index id)` | 
`public inline Index `[`TL`](#classfp_1_1implementation_1_1PlanarTriangulation_1aab05fb54ef914c9be0eb9422a7700c7f)`(Index id)` | 
`public inline Index `[`T`](#classfp_1_1implementation_1_1PlanarTriangulation_1a5eefc854b4e1531b1ef1ea44f6b4f2e7)`(Index id)` | 
`public inline Index `[`TR`](#classfp_1_1implementation_1_1PlanarTriangulation_1ab7c526ff6f814769a010dd37d5c52582)`(Index id)` | 
`public inline Index `[`L`](#classfp_1_1implementation_1_1PlanarTriangulation_1ad7a6dd490ed00f604836df08e7ec2625)`(Index id)` | 
`public inline Index `[`R`](#classfp_1_1implementation_1_1PlanarTriangulation_1adf2f574e5e8025fe7c8d0ac862a858b1)`(Index id)` | 
`public inline Index `[`BL`](#classfp_1_1implementation_1_1PlanarTriangulation_1a66e10ddad7569b7a6079b9e1233f42ff)`(Index id)` | 
`public inline Index `[`B`](#classfp_1_1implementation_1_1PlanarTriangulation_1ab6f662dba924c83f0a611a2dcbb355c9)`(Index id)` | 
`public inline Index `[`BR`](#classfp_1_1implementation_1_1PlanarTriangulation_1aac6e25cd17db81d6bdec2414bdbab924)`(Index id)` | 
`public inline std::vector< Index > `[`bulk_odd_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a643e4914c43c721c5202ec98a6b110d5)`(Index id)` | 
`public inline std::vector< Index > `[`bulk_even_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a113f5940b6d4caa41744df7675105240)`(Index id)` | 
`public inline std::vector< Index > `[`top_boundary_odd_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a2bb0d483132c0589712332fd041e4d83)`(Index id)` | 
`public inline std::vector< Index > `[`top_boundary_even_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1ae9631cd03d34381a92033a4fd6c446f0)`(Index id)` | 
`public inline std::vector< Index > `[`bottom_boundary_odd_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a1b3289931d0b19075cc6e947069fbd17)`(Index id)` | 
`public inline std::vector< Index > `[`bottom_boundary_even_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1ae03cafec8deb8d5d12556b35a30f69ee)`(Index id)` | 
`public inline std::vector< Index > `[`left_boundary_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a83c8a46cbdd7984831138467c68c8fb5)`(Index id)` | 
`public inline std::vector< Index > `[`right_boundary_odd_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a1c71389e3719ec6d5ccd3896196ba9b7)`(Index id)` | 
`public inline std::vector< Index > `[`right_boundary_even_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a4857fb598474bda4d187b005046a10a9)`(Index id)` | 
`public inline  `[`PlanarTriangulation`](#classfp_1_1implementation_1_1PlanarTriangulation_1ac3de0d8c33a0d7b73e43292fd6678011)`(Index n_length_inp,Index n_width)` | 

## Members

#### `public std::vector< std::vector< Index > > `[`nn_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1ae110bebb2fe410b09283148cc646a16f) <a id="classfp_1_1implementation_1_1PlanarTriangulation_1ae110bebb2fe410b09283148cc646a16f"></a>

#### `public std::vector< bool > `[`is_bulk`](#classfp_1_1implementation_1_1PlanarTriangulation_1a87c1bb5e3859339128aca05356885a9d) <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a87c1bb5e3859339128aca05356885a9d"></a>

#### `public inline Index `[`ij_to_id`](#classfp_1_1implementation_1_1PlanarTriangulation_1a4d016eed51e5f5c94574be0487d3e73d)`(Index i,Index j)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a4d016eed51e5f5c94574be0487d3e73d"></a>

#### `public inline Index `[`id_to_i`](#classfp_1_1implementation_1_1PlanarTriangulation_1a867781f34ed2761b60f527b277b2903d)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a867781f34ed2761b60f527b277b2903d"></a>

#### `public inline Index `[`id_to_j`](#classfp_1_1implementation_1_1PlanarTriangulation_1a2d38503ffb0dbbd7c873e716c81e962d)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a2d38503ffb0dbbd7c873e716c81e962d"></a>

#### `public inline Index `[`TL`](#classfp_1_1implementation_1_1PlanarTriangulation_1aab05fb54ef914c9be0eb9422a7700c7f)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1aab05fb54ef914c9be0eb9422a7700c7f"></a>

#### `public inline Index `[`T`](#classfp_1_1implementation_1_1PlanarTriangulation_1a5eefc854b4e1531b1ef1ea44f6b4f2e7)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a5eefc854b4e1531b1ef1ea44f6b4f2e7"></a>

#### `public inline Index `[`TR`](#classfp_1_1implementation_1_1PlanarTriangulation_1ab7c526ff6f814769a010dd37d5c52582)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1ab7c526ff6f814769a010dd37d5c52582"></a>

#### `public inline Index `[`L`](#classfp_1_1implementation_1_1PlanarTriangulation_1ad7a6dd490ed00f604836df08e7ec2625)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1ad7a6dd490ed00f604836df08e7ec2625"></a>

#### `public inline Index `[`R`](#classfp_1_1implementation_1_1PlanarTriangulation_1adf2f574e5e8025fe7c8d0ac862a858b1)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1adf2f574e5e8025fe7c8d0ac862a858b1"></a>

#### `public inline Index `[`BL`](#classfp_1_1implementation_1_1PlanarTriangulation_1a66e10ddad7569b7a6079b9e1233f42ff)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a66e10ddad7569b7a6079b9e1233f42ff"></a>

#### `public inline Index `[`B`](#classfp_1_1implementation_1_1PlanarTriangulation_1ab6f662dba924c83f0a611a2dcbb355c9)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1ab6f662dba924c83f0a611a2dcbb355c9"></a>

#### `public inline Index `[`BR`](#classfp_1_1implementation_1_1PlanarTriangulation_1aac6e25cd17db81d6bdec2414bdbab924)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1aac6e25cd17db81d6bdec2414bdbab924"></a>

#### `public inline std::vector< Index > `[`bulk_odd_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a643e4914c43c721c5202ec98a6b110d5)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a643e4914c43c721c5202ec98a6b110d5"></a>

#### `public inline std::vector< Index > `[`bulk_even_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a113f5940b6d4caa41744df7675105240)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a113f5940b6d4caa41744df7675105240"></a>

#### `public inline std::vector< Index > `[`top_boundary_odd_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a2bb0d483132c0589712332fd041e4d83)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a2bb0d483132c0589712332fd041e4d83"></a>

#### `public inline std::vector< Index > `[`top_boundary_even_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1ae9631cd03d34381a92033a4fd6c446f0)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1ae9631cd03d34381a92033a4fd6c446f0"></a>

#### `public inline std::vector< Index > `[`bottom_boundary_odd_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a1b3289931d0b19075cc6e947069fbd17)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a1b3289931d0b19075cc6e947069fbd17"></a>

#### `public inline std::vector< Index > `[`bottom_boundary_even_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1ae03cafec8deb8d5d12556b35a30f69ee)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1ae03cafec8deb8d5d12556b35a30f69ee"></a>

#### `public inline std::vector< Index > `[`left_boundary_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a83c8a46cbdd7984831138467c68c8fb5)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a83c8a46cbdd7984831138467c68c8fb5"></a>

#### `public inline std::vector< Index > `[`right_boundary_odd_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a1c71389e3719ec6d5ccd3896196ba9b7)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a1c71389e3719ec6d5ccd3896196ba9b7"></a>

#### `public inline std::vector< Index > `[`right_boundary_even_j_neighbor_ids`](#classfp_1_1implementation_1_1PlanarTriangulation_1a4857fb598474bda4d187b005046a10a9)`(Index id)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1a4857fb598474bda4d187b005046a10a9"></a>

#### `public inline  `[`PlanarTriangulation`](#classfp_1_1implementation_1_1PlanarTriangulation_1ac3de0d8c33a0d7b73e43292fd6678011)`(Index n_length_inp,Index n_width)` <a id="classfp_1_1implementation_1_1PlanarTriangulation_1ac3de0d8c33a0d7b73e43292fd6678011"></a>

# struct `fp::implementation::SimpleNodeData` <a id="structfp_1_1implementation_1_1SimpleNodeData"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`hash`](#structfp_1_1implementation_1_1SimpleNodeData_1af0e47cbba5b8c5c45490a5d598df91a4) | 
`public Index `[`id`](#structfp_1_1implementation_1_1SimpleNodeData_1a31267fab30c23c358f957d607f817a94) | 
`public `[`vec3`](#classfp_1_1vec3)`< Real > `[`pos`](#structfp_1_1implementation_1_1SimpleNodeData_1acfa6709fd9a86cd784413952f1e29388) | 
`public std::unordered_set< std::string > `[`nn_hashes`](#structfp_1_1implementation_1_1SimpleNodeData_1a71e95061a26523f002f7c9de893df4d6) | 

## Members

#### `public std::string `[`hash`](#structfp_1_1implementation_1_1SimpleNodeData_1af0e47cbba5b8c5c45490a5d598df91a4) <a id="structfp_1_1implementation_1_1SimpleNodeData_1af0e47cbba5b8c5c45490a5d598df91a4"></a>

#### `public Index `[`id`](#structfp_1_1implementation_1_1SimpleNodeData_1a31267fab30c23c358f957d607f817a94) <a id="structfp_1_1implementation_1_1SimpleNodeData_1a31267fab30c23c358f957d607f817a94"></a>

#### `public `[`vec3`](#classfp_1_1vec3)`< Real > `[`pos`](#structfp_1_1implementation_1_1SimpleNodeData_1acfa6709fd9a86cd784413952f1e29388) <a id="structfp_1_1implementation_1_1SimpleNodeData_1acfa6709fd9a86cd784413952f1e29388"></a>

#### `public std::unordered_set< std::string > `[`nn_hashes`](#structfp_1_1implementation_1_1SimpleNodeData_1a71e95061a26523f002f7c9de893df4d6) <a id="structfp_1_1implementation_1_1SimpleNodeData_1a71e95061a26523f002f7c9de893df4d6"></a>

Generated by [Moxygen](https://sourcey.com/moxygen)