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
`struct `[`fp::Node`](#structfp_1_1Node) | This is a DUMB DATA STRUCTURE, meaning that it is not responsible for the coherence of the data that it contains. I.e. it will never check if the curvature is the norm of the curvature vector or if the nn_ids and nn_distances are in the correct order. However it does check the data for consistency. It will match the length of nn_ids and nn_distances. And pop and add both of them together.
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
`public  `[`Triangulation`](#classfp_1_1Triangulation_1a2399a8eb9e819ae40b195f8eebad7f84)`() = default` | 
`public inline  explicit `[`Triangulation`](#classfp_1_1Triangulation_1a9c5519d27c1b1cd3e3254eb3e5a69faf)`(Json const & nodes_input,Real verlet_radius)` | 
`public inline  `[`Triangulation`](#classfp_1_1Triangulation_1a3e5bf79d937757079cf738917a0ce172)`(Json const & nodes_input,Real R_initial_input,Real verlet_radius)` | 
`public inline  `[`Triangulation`](#classfp_1_1Triangulation_1aa024c8a0506ba013902be209f7444b34)`(Index nNodesIter,Real R_initial_input,Real verlet_radius_inp)` | 
`public inline void `[`make_verlet_list`](#classfp_1_1Triangulation_1a6074339d464c3df01e956104ea76d0cc)`()` | 
`public inline void `[`translate_all_nodes`](#classfp_1_1Triangulation_1a67493bce9815a4aad03a5b0599c20c14)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & translation_vector)` | 
`public inline void `[`initiate_real_mass_center`](#classfp_1_1Triangulation_1ab0d044a6e0b2449cddfea5d492f9ecfb)`()` | 
`public inline void `[`initiate_simple_mass_center`](#classfp_1_1Triangulation_1a3ba027610115734427cb4e6435bcbd31)`()` | 
`public inline void `[`move_node`](#classfp_1_1Triangulation_1aaa870b35bb7cf3bfce2788a7c3f5ed48)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & displacement_vector)` | 
`public inline void `[`emplace_before`](#classfp_1_1Triangulation_1a2af84b15c5cf26c29bf90c403bf87620)`(Index center_node_id,Index anchor_id,Index new_value)` | 
`public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`flip_bond`](#classfp_1_1Triangulation_1a49d14983e5ef43be6de65cc22579b108)`(Index node_id,Index nn_id,Real min_bond_length_square,Real max_bond_length_square)` | 
`public inline void `[`unflip_bond`](#classfp_1_1Triangulation_1aa2a7ffbd3d41650cbdc56d5470e9393c)`(Index node_id,Index nn_id,`[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > const & common_nns)` | 
`public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`make_the_flip`](#classfp_1_1Triangulation_1a863f83fa69a853cd899345122b0f4a92)`(Index node_id,Index nn_id,Index common_nn_j_m_1,Index common_nn_j_p_1)` | 
`public inline void `[`update_node_geometry`](#classfp_1_1Triangulation_1a0d8b6eade6bfa698e7ef7826094d0af3)`(Index node_id)` | 
`public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`get_two_ring_geometry`](#classfp_1_1Triangulation_1a49de2bb47d47e7bdba9311b0dddca7d6)`(Index node_id) const` | 
`public inline void `[`update_two_ring_geometry`](#classfp_1_1Triangulation_1a2fe343af29c85888bb2760fdc8a0463a)`(Index node_id)` | 
`public inline void `[`ellipse_fy_cell`](#classfp_1_1Triangulation_1abc0b79119dbdbaf39df67371a0953c9e)`(Real x_stretch,Real y_stretch,Real z_stretch)` | 
`public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`get_diamond_geometry`](#classfp_1_1Triangulation_1a662ce0d2f1c218c512edf7797e677013)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1) const` | 
`public inline void `[`update_diamond_geometry`](#classfp_1_1Triangulation_1acb3a113c19a6956a3e560a84086898c8)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1)` | 
`public inline Index `[`size`](#classfp_1_1Triangulation_1a9247b2151ff3a493fcedc0704d1e10c1)`() const` | 
`public inline const `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#classfp_1_1Triangulation_1a4e250bc93dc61c16a22d08a3c77be486)`(Index idx) const` | 
`public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`mass_center`](#classfp_1_1Triangulation_1a67143e2b0c35f99cd3d1c8993836f00b)`() const` | 
`public inline const `[`Nodes`](#structfp_1_1Nodes)`< Real, Index > & `[`nodes`](#classfp_1_1Triangulation_1a367eb14bb92a2b5973c54dd1f595e139)`() const` | 
`public inline Json `[`egg_data`](#classfp_1_1Triangulation_1a7c34847d83d1b663bd46e5c1a8aa21d9)`() const` | 
`public inline const `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > & `[`global_geometry`](#classfp_1_1Triangulation_1abb52f8c1128f13628e40e394a633ea2f)`() const` | 
`public inline void `[`make_global_geometry`](#classfp_1_1Triangulation_1ac817516dae1b60b0e24a43c42042f86d)`()` | 

## Members

#### `public  `[`Triangulation`](#classfp_1_1Triangulation_1a2399a8eb9e819ae40b195f8eebad7f84)`() = default` <a id="classfp_1_1Triangulation_1a2399a8eb9e819ae40b195f8eebad7f84"></a>

#### `public inline  explicit `[`Triangulation`](#classfp_1_1Triangulation_1a9c5519d27c1b1cd3e3254eb3e5a69faf)`(Json const & nodes_input,Real verlet_radius)` <a id="classfp_1_1Triangulation_1a9c5519d27c1b1cd3e3254eb3e5a69faf"></a>

#### `public inline  `[`Triangulation`](#classfp_1_1Triangulation_1a3e5bf79d937757079cf738917a0ce172)`(Json const & nodes_input,Real R_initial_input,Real verlet_radius)` <a id="classfp_1_1Triangulation_1a3e5bf79d937757079cf738917a0ce172"></a>

#### `public inline  `[`Triangulation`](#classfp_1_1Triangulation_1aa024c8a0506ba013902be209f7444b34)`(Index nNodesIter,Real R_initial_input,Real verlet_radius_inp)` <a id="classfp_1_1Triangulation_1aa024c8a0506ba013902be209f7444b34"></a>

#### `public inline void `[`make_verlet_list`](#classfp_1_1Triangulation_1a6074339d464c3df01e956104ea76d0cc)`()` <a id="classfp_1_1Triangulation_1a6074339d464c3df01e956104ea76d0cc"></a>

#### `public inline void `[`translate_all_nodes`](#classfp_1_1Triangulation_1a67493bce9815a4aad03a5b0599c20c14)`(`[`vec3`](#classfp_1_1vec3)`< Real > const & translation_vector)` <a id="classfp_1_1Triangulation_1a67493bce9815a4aad03a5b0599c20c14"></a>

#### `public inline void `[`initiate_real_mass_center`](#classfp_1_1Triangulation_1ab0d044a6e0b2449cddfea5d492f9ecfb)`()` <a id="classfp_1_1Triangulation_1ab0d044a6e0b2449cddfea5d492f9ecfb"></a>

#### `public inline void `[`initiate_simple_mass_center`](#classfp_1_1Triangulation_1a3ba027610115734427cb4e6435bcbd31)`()` <a id="classfp_1_1Triangulation_1a3ba027610115734427cb4e6435bcbd31"></a>

#### `public inline void `[`move_node`](#classfp_1_1Triangulation_1aaa870b35bb7cf3bfce2788a7c3f5ed48)`(Index node_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & displacement_vector)` <a id="classfp_1_1Triangulation_1aaa870b35bb7cf3bfce2788a7c3f5ed48"></a>

#### `public inline void `[`emplace_before`](#classfp_1_1Triangulation_1a2af84b15c5cf26c29bf90c403bf87620)`(Index center_node_id,Index anchor_id,Index new_value)` <a id="classfp_1_1Triangulation_1a2af84b15c5cf26c29bf90c403bf87620"></a>

#### `public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`flip_bond`](#classfp_1_1Triangulation_1a49d14983e5ef43be6de65cc22579b108)`(Index node_id,Index nn_id,Real min_bond_length_square,Real max_bond_length_square)` <a id="classfp_1_1Triangulation_1a49d14983e5ef43be6de65cc22579b108"></a>

#### `public inline void `[`unflip_bond`](#classfp_1_1Triangulation_1aa2a7ffbd3d41650cbdc56d5470e9393c)`(Index node_id,Index nn_id,`[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > const & common_nns)` <a id="classfp_1_1Triangulation_1aa2a7ffbd3d41650cbdc56d5470e9393c"></a>

#### `public inline `[`BondFlipData`](#structfp_1_1BondFlipData)`< Index > `[`make_the_flip`](#classfp_1_1Triangulation_1a863f83fa69a853cd899345122b0f4a92)`(Index node_id,Index nn_id,Index common_nn_j_m_1,Index common_nn_j_p_1)` <a id="classfp_1_1Triangulation_1a863f83fa69a853cd899345122b0f4a92"></a>

#### `public inline void `[`update_node_geometry`](#classfp_1_1Triangulation_1a0d8b6eade6bfa698e7ef7826094d0af3)`(Index node_id)` <a id="classfp_1_1Triangulation_1a0d8b6eade6bfa698e7ef7826094d0af3"></a>

#### `public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`get_two_ring_geometry`](#classfp_1_1Triangulation_1a49de2bb47d47e7bdba9311b0dddca7d6)`(Index node_id) const` <a id="classfp_1_1Triangulation_1a49de2bb47d47e7bdba9311b0dddca7d6"></a>

#### `public inline void `[`update_two_ring_geometry`](#classfp_1_1Triangulation_1a2fe343af29c85888bb2760fdc8a0463a)`(Index node_id)` <a id="classfp_1_1Triangulation_1a2fe343af29c85888bb2760fdc8a0463a"></a>

#### `public inline void `[`ellipse_fy_cell`](#classfp_1_1Triangulation_1abc0b79119dbdbaf39df67371a0953c9e)`(Real x_stretch,Real y_stretch,Real z_stretch)` <a id="classfp_1_1Triangulation_1abc0b79119dbdbaf39df67371a0953c9e"></a>

#### `public inline `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > `[`get_diamond_geometry`](#classfp_1_1Triangulation_1a662ce0d2f1c218c512edf7797e677013)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1) const` <a id="classfp_1_1Triangulation_1a662ce0d2f1c218c512edf7797e677013"></a>

#### `public inline void `[`update_diamond_geometry`](#classfp_1_1Triangulation_1acb3a113c19a6956a3e560a84086898c8)`(Index node_id,Index nn_id,Index cnn_0,Index cnn_1)` <a id="classfp_1_1Triangulation_1acb3a113c19a6956a3e560a84086898c8"></a>

#### `public inline Index `[`size`](#classfp_1_1Triangulation_1a9247b2151ff3a493fcedc0704d1e10c1)`() const` <a id="classfp_1_1Triangulation_1a9247b2151ff3a493fcedc0704d1e10c1"></a>

#### `public inline const `[`Node`](#structfp_1_1Node)`< Real, Index > & `[`operator[]`](#classfp_1_1Triangulation_1a4e250bc93dc61c16a22d08a3c77be486)`(Index idx) const` <a id="classfp_1_1Triangulation_1a4e250bc93dc61c16a22d08a3c77be486"></a>

#### `public inline const `[`vec3`](#classfp_1_1vec3)`< Real > & `[`mass_center`](#classfp_1_1Triangulation_1a67143e2b0c35f99cd3d1c8993836f00b)`() const` <a id="classfp_1_1Triangulation_1a67143e2b0c35f99cd3d1c8993836f00b"></a>

#### `public inline const `[`Nodes`](#structfp_1_1Nodes)`< Real, Index > & `[`nodes`](#classfp_1_1Triangulation_1a367eb14bb92a2b5973c54dd1f595e139)`() const` <a id="classfp_1_1Triangulation_1a367eb14bb92a2b5973c54dd1f595e139"></a>

#### `public inline Json `[`egg_data`](#classfp_1_1Triangulation_1a7c34847d83d1b663bd46e5c1a8aa21d9)`() const` <a id="classfp_1_1Triangulation_1a7c34847d83d1b663bd46e5c1a8aa21d9"></a>

#### `public inline const `[`Geometry`](#structfp_1_1Geometry)`< Real, Index > & `[`global_geometry`](#classfp_1_1Triangulation_1abb52f8c1128f13628e40e394a633ea2f)`() const` <a id="classfp_1_1Triangulation_1abb52f8c1128f13628e40e394a633ea2f"></a>

#### `public inline void `[`make_global_geometry`](#classfp_1_1Triangulation_1ac817516dae1b60b0e24a43c42042f86d)`()` <a id="classfp_1_1Triangulation_1ac817516dae1b60b0e24a43c42042f86d"></a>

# class `fp::vec3` <a id="classfp_1_1vec3"></a>

Own implementation of a 3D vector. To keep the external dependencies low, flippy implements it's own 3D vector class with basic functionality like dot product and cross product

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
`public Type `[`x`](#classfp_1_1vec3_1acc170a886bb6c9dea44fa97cb4a138dd) | 
`public Type `[`y`](#classfp_1_1vec3_1ad087573320ce961ad5497b5900a39428) | 
`public Type `[`z`](#classfp_1_1vec3_1a73b190f388969824984efb004f835e82) | 
`public inline void `[`add`](#classfp_1_1vec3_1aa8969b650a06c0ea6a9d24a0635ef163)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v)` | 
`public inline void `[`subtract`](#classfp_1_1vec3_1ad5e0c82d7672942d57e58ce0f2b88e4b)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v)` | 
`public inline void `[`scale`](#classfp_1_1vec3_1acbd2fb08570fc511d84fbad5fc06ecda)`(Type s)` | 
`public inline Type `[`dot`](#classfp_1_1vec3_1a04f422cd9dd5ed56c148f1ea4340373b)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v) const` | 
`public inline constexpr std::size_t `[`size`](#classfp_1_1vec3_1aaad93a76575e11253c5e292fc69f862c)`() const` | 
`public inline `[`vec3`](#classfp_1_1vec3)`< Type > `[`cross`](#classfp_1_1vec3_1a16e5e225deca47f98b9941ea5ad3c471)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & other) const` | 
`public inline Type `[`norm`](#classfp_1_1vec3_1a3f47055c59ace4c0cb39f2a247476fc3)`() const` | 
`public inline Type `[`norm_square`](#classfp_1_1vec3_1ae59375c0aa9f6cf93c15e348496fd83d)`() const` | 
`public inline void `[`normalize`](#classfp_1_1vec3_1a65599285a39c62b07032b93f87946e7f)`()` | 
`public bool `[`operator==`](#classfp_1_1vec3_1a2201821c3ef096f31e2c48918169641a)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & other) const = default` | 
`public template<>`  <br/>`inline requires std::is_integral_v< Index > Type & `[`operator[]`](#classfp_1_1vec3_1af86ffe88263450944c4bfc369774acf9)`(Index idx)` | 
`public template<>`  <br/>`inline requires std::is_integral_v< Index > const Type & `[`operator[]`](#classfp_1_1vec3_1ab219b3ed347c80f34cfc8373243b19fc)`(Index idx) const` | 

## Members

#### `public Type `[`x`](#classfp_1_1vec3_1acc170a886bb6c9dea44fa97cb4a138dd) <a id="classfp_1_1vec3_1acc170a886bb6c9dea44fa97cb4a138dd"></a>

#### `public Type `[`y`](#classfp_1_1vec3_1ad087573320ce961ad5497b5900a39428) <a id="classfp_1_1vec3_1ad087573320ce961ad5497b5900a39428"></a>

#### `public Type `[`z`](#classfp_1_1vec3_1a73b190f388969824984efb004f835e82) <a id="classfp_1_1vec3_1a73b190f388969824984efb004f835e82"></a>

#### `public inline void `[`add`](#classfp_1_1vec3_1aa8969b650a06c0ea6a9d24a0635ef163)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v)` <a id="classfp_1_1vec3_1aa8969b650a06c0ea6a9d24a0635ef163"></a>

#### `public inline void `[`subtract`](#classfp_1_1vec3_1ad5e0c82d7672942d57e58ce0f2b88e4b)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v)` <a id="classfp_1_1vec3_1ad5e0c82d7672942d57e58ce0f2b88e4b"></a>

#### `public inline void `[`scale`](#classfp_1_1vec3_1acbd2fb08570fc511d84fbad5fc06ecda)`(Type s)` <a id="classfp_1_1vec3_1acbd2fb08570fc511d84fbad5fc06ecda"></a>

#### `public inline Type `[`dot`](#classfp_1_1vec3_1a04f422cd9dd5ed56c148f1ea4340373b)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & v) const` <a id="classfp_1_1vec3_1a04f422cd9dd5ed56c148f1ea4340373b"></a>

#### `public inline constexpr std::size_t `[`size`](#classfp_1_1vec3_1aaad93a76575e11253c5e292fc69f862c)`() const` <a id="classfp_1_1vec3_1aaad93a76575e11253c5e292fc69f862c"></a>

#### `public inline `[`vec3`](#classfp_1_1vec3)`< Type > `[`cross`](#classfp_1_1vec3_1a16e5e225deca47f98b9941ea5ad3c471)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & other) const` <a id="classfp_1_1vec3_1a16e5e225deca47f98b9941ea5ad3c471"></a>

#### `public inline Type `[`norm`](#classfp_1_1vec3_1a3f47055c59ace4c0cb39f2a247476fc3)`() const` <a id="classfp_1_1vec3_1a3f47055c59ace4c0cb39f2a247476fc3"></a>

#### `public inline Type `[`norm_square`](#classfp_1_1vec3_1ae59375c0aa9f6cf93c15e348496fd83d)`() const` <a id="classfp_1_1vec3_1ae59375c0aa9f6cf93c15e348496fd83d"></a>

#### `public inline void `[`normalize`](#classfp_1_1vec3_1a65599285a39c62b07032b93f87946e7f)`()` <a id="classfp_1_1vec3_1a65599285a39c62b07032b93f87946e7f"></a>

#### `public bool `[`operator==`](#classfp_1_1vec3_1a2201821c3ef096f31e2c48918169641a)`(`[`vec3`](#classfp_1_1vec3)`< Type > const & other) const = default` <a id="classfp_1_1vec3_1a2201821c3ef096f31e2c48918169641a"></a>

#### `public template<>`  <br/>`inline requires std::is_integral_v< Index > Type & `[`operator[]`](#classfp_1_1vec3_1af86ffe88263450944c4bfc369774acf9)`(Index idx)` <a id="classfp_1_1vec3_1af86ffe88263450944c4bfc369774acf9"></a>

#### `public template<>`  <br/>`inline requires std::is_integral_v< Index > const Type & `[`operator[]`](#classfp_1_1vec3_1ab219b3ed347c80f34cfc8373243b19fc)`(Index idx) const` <a id="classfp_1_1vec3_1ab219b3ed347c80f34cfc8373243b19fc"></a>

# struct `fp::Node` <a id="structfp_1_1Node"></a>

This is a DUMB DATA STRUCTURE, meaning that it is not responsible for the coherence of the data that it contains. I.e. it will never check if the curvature is the norm of the curvature vector or if the nn_ids and nn_distances are in the correct order. However it does check the data for consistency. It will match the length of nn_ids and nn_distances. And pop and add both of them together.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Index `[`id`](#structfp_1_1Node_1a4743d523ce7d4e1ea613d685af1da9be) | 
`public Real `[`area`](#structfp_1_1Node_1a740dc7b51916c9ac29674b7c6dae5dbc) | 
`public Real `[`volume`](#structfp_1_1Node_1ae0618b10496535a019b5a99cdc721dca) | 
`public Real `[`scaled_curvature_energy`](#structfp_1_1Node_1a702e9d8c715191ea093feeb42f167adc) | 
`public `[`vec3`](#classfp_1_1vec3)`< Real > `[`pos`](#structfp_1_1Node_1a10be91bc755ce112845d1f0a0b96c976) | 
`public `[`vec3`](#classfp_1_1vec3)`< Real > `[`curvature_vec`](#structfp_1_1Node_1a2b801251ab545ad8d931d09583920537) | 
`public std::vector< Index > `[`nn_ids`](#structfp_1_1Node_1ae2e0c5a97ae4f47cff41a692ac6ce79a) | nn_ids contains the ids of nodes that are connected to this node
`public std::vector< `[`vec3`](#classfp_1_1vec3)`< Real > > `[`nn_distances`](#structfp_1_1Node_1a7d7b5f362addd1bb5249f573b16d0a90) | Verlet list contains the ids of nodes that are close to this node.
`public std::vector< Index > `[`verlet_list`](#structfp_1_1Node_1aff4450fcb2eb2524fcb0c9025b69bc6a) | 
`public inline void `[`pop_nn`](#structfp_1_1Node_1acf3d0a7d0c7425beb820fb453c240ed3)`(Index to_pop_nn_id)` | 
`public inline auto `[`find_nns_loc_pointer`](#structfp_1_1Node_1a469f3b90006faf7ee4304eee9629ceac)`(Index to_pop_nn_id)` | 
`public inline void `[`emplace_nn_id`](#structfp_1_1Node_1aefc063b2ef6645bfea2e258260a5236a)`(Index to_emplace_nn_id,`[`vec3`](#classfp_1_1vec3)`< Real > const & to_emplace_nn_pos,Index loc_idx)` | 
`public inline `[`vec3`](#classfp_1_1vec3)`< Real > const  & `[`get_distance_vector_to`](#structfp_1_1Node_1ae1a4f81ce5ce30d98c5baa38375d752e)`(Index nn_id) const` | 
`public bool `[`operator==`](#structfp_1_1Node_1a8bc7daf80f3048d114e9adfe442c5069)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & other_node) const = default` | 

## Members

#### `public Index `[`id`](#structfp_1_1Node_1a4743d523ce7d4e1ea613d685af1da9be) <a id="structfp_1_1Node_1a4743d523ce7d4e1ea613d685af1da9be"></a>

#### `public Real `[`area`](#structfp_1_1Node_1a740dc7b51916c9ac29674b7c6dae5dbc) <a id="structfp_1_1Node_1a740dc7b51916c9ac29674b7c6dae5dbc"></a>

#### `public Real `[`volume`](#structfp_1_1Node_1ae0618b10496535a019b5a99cdc721dca) <a id="structfp_1_1Node_1ae0618b10496535a019b5a99cdc721dca"></a>

#### `public Real `[`scaled_curvature_energy`](#structfp_1_1Node_1a702e9d8c715191ea093feeb42f167adc) <a id="structfp_1_1Node_1a702e9d8c715191ea093feeb42f167adc"></a>

#### `public `[`vec3`](#classfp_1_1vec3)`< Real > `[`pos`](#structfp_1_1Node_1a10be91bc755ce112845d1f0a0b96c976) <a id="structfp_1_1Node_1a10be91bc755ce112845d1f0a0b96c976"></a>

#### `public `[`vec3`](#classfp_1_1vec3)`< Real > `[`curvature_vec`](#structfp_1_1Node_1a2b801251ab545ad8d931d09583920537) <a id="structfp_1_1Node_1a2b801251ab545ad8d931d09583920537"></a>

#### `public std::vector< Index > `[`nn_ids`](#structfp_1_1Node_1ae2e0c5a97ae4f47cff41a692ac6ce79a) <a id="structfp_1_1Node_1ae2e0c5a97ae4f47cff41a692ac6ce79a"></a>

nn_ids contains the ids of nodes that are connected to this node

#### `public std::vector< `[`vec3`](#classfp_1_1vec3)`< Real > > `[`nn_distances`](#structfp_1_1Node_1a7d7b5f362addd1bb5249f573b16d0a90) <a id="structfp_1_1Node_1a7d7b5f362addd1bb5249f573b16d0a90"></a>

Verlet list contains the ids of nodes that are close to this node.

#### `public std::vector< Index > `[`verlet_list`](#structfp_1_1Node_1aff4450fcb2eb2524fcb0c9025b69bc6a) <a id="structfp_1_1Node_1aff4450fcb2eb2524fcb0c9025b69bc6a"></a>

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
`public inline  `[`Nodes`](#structfp_1_1Nodes_1a3deb88f892d9a3ee1c9ba1886ba1c719)`(std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index >> data_inp,Real verlet_radius_inp)` | 
`public inline  explicit `[`Nodes`](#structfp_1_1Nodes_1abfa3c69f2692b6abaef71edba96a4c9a)`(Json const & node_dict,Real verlet_radius_inp)` | 
`public inline void `[`make_verlet_list`](#structfp_1_1Nodes_1adada47a638623a908229cbd810fbf715)`()` | 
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
`public inline Real `[`scaled_curvature_energy`](#structfp_1_1Nodes_1abd0be0f77e8ae7693cac1acd2f216922)`(Index node_id) const` | 
`public inline void `[`set_scaled_curvature_energy`](#structfp_1_1Nodes_1acd6c30359124c7975e6fd0decd2e8fdb)`(Index node_id,Real new_sce)` | 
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

#### `public inline  `[`Nodes`](#structfp_1_1Nodes_1a3deb88f892d9a3ee1c9ba1886ba1c719)`(std::vector< `[`Node`](#structfp_1_1Node)`< Real, Index >> data_inp,Real verlet_radius_inp)` <a id="structfp_1_1Nodes_1a3deb88f892d9a3ee1c9ba1886ba1c719"></a>

#### `public inline  explicit `[`Nodes`](#structfp_1_1Nodes_1abfa3c69f2692b6abaef71edba96a4c9a)`(Json const & node_dict,Real verlet_radius_inp)` <a id="structfp_1_1Nodes_1abfa3c69f2692b6abaef71edba96a4c9a"></a>

#### `public inline void `[`make_verlet_list`](#structfp_1_1Nodes_1adada47a638623a908229cbd810fbf715)`()` <a id="structfp_1_1Nodes_1adada47a638623a908229cbd810fbf715"></a>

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

#### `public inline Real `[`scaled_curvature_energy`](#structfp_1_1Nodes_1abd0be0f77e8ae7693cac1acd2f216922)`(Index node_id) const` <a id="structfp_1_1Nodes_1abd0be0f77e8ae7693cac1acd2f216922"></a>

#### `public inline void `[`set_scaled_curvature_energy`](#structfp_1_1Nodes_1acd6c30359124c7975e6fd0decd2e8fdb)`(Index node_id,Real new_sce)` <a id="structfp_1_1Nodes_1acd6c30359124c7975e6fd0decd2e8fdb"></a>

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
`public Real `[`dA_K2`](#structfp_1_1Geometry_1a2530cee0d3d049fa7b52f09f43a331e9) | 
`public inline  `[`Geometry`](#structfp_1_1Geometry_1a6bababab0cc9d995cd9d52dfc87442a0)`()` | 
`public inline  explicit `[`Geometry`](#structfp_1_1Geometry_1a6627a3e6e7ec703d8db7c756464aed8e)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` | 
`public inline  `[`Geometry`](#structfp_1_1Geometry_1a42f74c93bc4327a18baded0ccca5328d)`(Real area_inp,Real volume_inp,Real dA_K2_inp)` | 
`public inline void `[`operator+=`](#structfp_1_1Geometry_1af64274f242f134f791bb381ce1419753)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` | 

## Members

#### `public Real `[`area`](#structfp_1_1Geometry_1a261444235eb423476167d8185b59cd67) <a id="structfp_1_1Geometry_1a261444235eb423476167d8185b59cd67"></a>

#### `public Real `[`volume`](#structfp_1_1Geometry_1a04eb3d9d41651703001ab4601a1fd353) <a id="structfp_1_1Geometry_1a04eb3d9d41651703001ab4601a1fd353"></a>

#### `public Real `[`dA_K2`](#structfp_1_1Geometry_1a2530cee0d3d049fa7b52f09f43a331e9) <a id="structfp_1_1Geometry_1a2530cee0d3d049fa7b52f09f43a331e9"></a>

#### `public inline  `[`Geometry`](#structfp_1_1Geometry_1a6bababab0cc9d995cd9d52dfc87442a0)`()` <a id="structfp_1_1Geometry_1a6bababab0cc9d995cd9d52dfc87442a0"></a>

#### `public inline  explicit `[`Geometry`](#structfp_1_1Geometry_1a6627a3e6e7ec703d8db7c756464aed8e)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` <a id="structfp_1_1Geometry_1a6627a3e6e7ec703d8db7c756464aed8e"></a>

#### `public inline  `[`Geometry`](#structfp_1_1Geometry_1a42f74c93bc4327a18baded0ccca5328d)`(Real area_inp,Real volume_inp,Real dA_K2_inp)` <a id="structfp_1_1Geometry_1a42f74c93bc4327a18baded0ccca5328d"></a>

#### `public inline void `[`operator+=`](#structfp_1_1Geometry_1af64274f242f134f791bb381ce1419753)`(`[`Node`](#structfp_1_1Node)`< Real, Index > const & node)` <a id="structfp_1_1Geometry_1af64274f242f134f791bb381ce1419753"></a>

# namespace `fp::implementation` <a id="namespacefp_1_1implementation"></a>

The API stability of the functions in the implementation namespace is not guaranteed! Functions that are part of the implementation namespace are not part of the public facing API and are not intended fot the end-user. Since flippy is a headers only library this could not be hidden in source files.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`enum `[`TriangleRegion`](#namespacefp_1_1implementation_1a05863b0b8f9c53511249d3ae5b286f4c)            | 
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

#### `enum `[`TriangleRegion`](#namespacefp_1_1implementation_1a05863b0b8f9c53511249d3ae5b286f4c) <a id="namespacefp_1_1implementation_1a05863b0b8f9c53511249d3ae5b286f4c"></a>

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