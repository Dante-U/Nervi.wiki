# Nervi Architecture Openscad Library Cheat Sheet

## LibFile: space.scad

### Section: 

Constants: [`WALL_DEFAULT`](./space.scad#constant-wall_default)
><code>[space](./space.scad#module-space)(l, w, h, wall,[except], [wall\_material], [debug], [spin], [info], [name]);</code>  


## LibFile: roof.scad

### Section: 

><code>[gableRoof](./roof.scad#module-gableroof)(pitch,axis,l,w,h,wall,thickness);</code>  

><code>[roofCut](./roof.scad#module-roofcut)(angle,rot\_axis,rot\_anchor,axis,[height\_cut]);</code>  

><code>[hippedRoof](./roof.scad#module-hippedroof)(pitch, l, w, h, wall, extension, debug, anchor, spin, orient);</code>  


## LibFile: stairs.scad

### Section: 

Constants: [`STANDARD_MOUNT`](./stairs.scad#constant-standard_mount) [`FLUSH_MOUNT`](./stairs.scad#constant-flush_mount) [`STRAIGHT`](./stairs.scad#constant-straight) [`L_SHAPED`](./stairs.scad#constant-l_shaped) [`U_SHAPED`](./stairs.scad#constant-u_shaped)
><code>[handrail](./stairs.scad#module-handrail)( w,total\_rise,[l],[rise],[run],[sides],mount,[rail\_height],[rail\_width],[post\_diam],[post\_interval],[material\_rail],[material\_post] );</code>  


## LibFile: masonry-structure.scad

### Section: 

><code>[slab](./masonry-structure.scad#module-slab)(length, width, wall, thickness, material, unit\_price, anchor, spin, info, ifc\_guid);</code>  

><code>footingStrip(length, width, thickness, material, unit\_price, anchor, spin, orient, info, ifc\_guid);</code>  

><code>[footingPad](./masonry-structure.scad#module-footingpad)(length, width, thickness, material, unit\_price, anchor, spin, orient, info, ifc\_guid);</code>  

><code>[footingPileCap](./masonry-structure.scad#module-footingpilecap)(length, width, thickness, material, unit\_price, anchor, spin, orient, info, ifc\_guid);</code>  

><code>[footingCaisson](./masonry-structure.scad#module-footingcaisson)(diam, depth, material, unit\_price, anchor, spin, orient, info, ifc\_guid);</code>  

><code>[pile](./masonry-structure.scad#module-pile)(diam, depth, type, material, unit\_price, anchor, spin, orient, info, ifc\_guid);</code>  


## LibFile: structure.scad

### Section: 

><code>[beam](./structure.scad#module-beam)(l, section, family, material, index, rounding, textSize, textDepth, textColor, info, cubic\_price, anchor, spin, orient);</code>  

><code>[pillar](./structure.scad#module-pillar)(l, section, diameter, family, material, index, rounding, textSize, textDepth, textColor, info, cubic\_price, anchor, spin, orient);</code>  

><code>[rectangularFrame](./structure.scad#module-rectangularframe)(iSize,oSize,section,[prioritize],[material],[anchor],[spin],[debug],[info])</code>  


## LibFile: wood-structure.scad

### Section: 

><code>[joist](./wood-structure.scad#module-joist)(l=2, w=1, spacing=400, dir=BACK);</code>  

><code>[deck](./wood-structure.scad#module-deck)(l=1, w=1.5, section=[100, 10], gap=10, dir=BACK);</code>  

><code>[vPanels](./wood-structure.scad#module-vpanels)( l, h, beam\_section, cross\_section, grid );</code>  

><code>[woodSheathing](./wood-structure.scad#module-woodsheathing)([l], [h], [wall], [panel], [thickness], [direction], [material], [info], [square\_price], [unit\_price], [anchor], [numbering], [indexed], [orient], [spin]);</code>  

><code>[plank](./wood-structure.scad#module-plank)(length, width, thickness, index, rounding, material, textSize, textDepth, textColor, info, anchor, spin, orient);</code>  

><code>[rectPillar](./wood-structure.scad#module-rectpillar)(l,section);</code>  

><code>[obliquePillar](./wood-structure.scad#module-obliquepillar)(l, section1,section2,angle,offset);</code>  


## LibFile: metal-structure.scad

### Section: 

><code>[extrudeMetalProfile](./metal-structure.scad#module-extrudemetalprofile)(section\_name, length, args, [anchor], [spin], [orient])</code>  


## LibFile: furniture.scad

### Section: 

><code>shifts = [placeFurniture](./furniture.scad#functionmodule-placefurniture)(anchors, inset, vAlign);</code>  
><code>[placeFurniture](./furniture.scad#functionmodule-placefurniture)(anchors, inset, debug, info ) { children(); }</code>  


## LibFile: electronic.scad

### Section: 

><code>[television](./electronic.scad#module-television)(size, height, anchor, spin, orient, info, ifc\_guid);</code>  


## LibFile: equipment.scad

### Section: 

><code>[waterTank](./equipment.scad#module-watertank)(d, h, capacity, material, unit\_price, weight, anchor, spin, info);</code>  


## LibFile: lighting.scad

### Section: 

><code>types = [spotTypes](./lighting.scad#function-spottypes)();</code>  

><code>specs = [spotSpecs](./lighting.scad#function-spotspecs)(name, [property]);</code>  

><code>[lightColor](./lighting.scad#module-lightcolor)(temp, [alpha]) { &lt;children&gt; }</code>  

><code>[spots](./lighting.scad#module-spots)([height], [ang], [count], [spacing], [anchor], [spin], [info]);</code>  

><code>[ledStrip](./lighting.scad#module-ledstrip)(length, [radius], [color\_temp], [lumens], [wattage], [anchor], [spin], [name], [info], [unit\_price]);</code>  

><code>[pendantLight](./lighting.scad#module-pendantlight)([type], [cordLength], [height], [width], [color\_temp], [lumens], [wattage], [anchor], [spin], [name], [info], [unit\_price]);</code>  


## LibFile: 2D.scad

### Section: 

><code>[arc](./_core/2D.scad#module-arc)(radius=50, thickness=10, start\_angle=0, end\_angle=180);</code>  

><code>[vesicaPiscis](./_core/2D.scad#module-vesicapiscis)(r);</code>  

><code>r = [radiusFromChord](./_core/2D.scad#function-radiusfromchord)(L=10, h=3); // Radius of circle with chord length 10 at y=3</code>  


## LibFile: assert.scad

### Section: 

><code>result = [is\_num\_positive](./_core/assert.scad#function-is_num_positive)(x);</code>  

><code>result = [is\_meters](./_core/assert.scad#function-is_meters)(x, [plausible=true]);</code>  

><code>result = [is\_between](./_core/assert.scad#function-is_between)(x, min, max, [min\_inc=true], [max\_inc=true]);</code>  

><code>result = [is\_greater\_than](./_core/assert.scad#function-is_greater_than)(x, threshold, [inclusive=true]);</code>  

><code>result = [is\_less\_than](./_core/assert.scad#function-is_less_than)(x, threshold, [inclusive=true]);</code>  

><code>result = [is\_dim\_pair](./_core/assert.scad#function-is_dim_pair)(dims);</code>  

><code>result = [isLine](./_core/assert.scad#function-isline)(path);</code>  

><code>result = [isPoint](./_core/assert.scad#function-ispoint)(pt); // 2D or 3D point return true</code>  


## LibFile: colors.scad

### Section: 

><code>spec = [matColorSpec](./_core/colors.scad#function-matcolorspec)(material, fallBack);</code>  

><code>[applyColor](./_core/colors.scad#module-applycolor)() { &lt;geometry&gt; }</code>  


## LibFile: constants.scad

### Section: 

Constants: [`X`](./_core/constants.scad#constant-x) [`Y`](./_core/constants.scad#constant-y) [`Z`](./_core/constants.scad#constant-z) [`HORIZONTAL`](./_core/constants.scad#constant-horizontal) [`VERTICAL`](./_core/constants.scad#constant-vertical) [`SIDES`](./_core/constants.scad#constant-sides) [`INCH`](./_core/constants.scad#constant-inch) [`FEET`](./_core/constants.scad#constant-feet) [`MM2_TO_M2`](./_core/constants.scad#constant-mm2_to_m2) [`MM3_TO_M3`](./_core/constants.scad#constant-mm3_to_m3) [`OFFSET`](./_core/constants.scad#constant-offset) [`CLEARANCE`](./_core/constants.scad#constant-clearance) [`CR`](./_core/constants.scad#constant-cr) [`EPSILON`](./_core/constants.scad#constant-epsilon) [`GRAVITY`](./_core/constants.scad#constant-gravity) [`RENDER_SIMPLIFIED`](./_core/constants.scad#constant-render_simplified) [`RENDER_STANDARD`](./_core/constants.scad#constant-render_standard) [`RENDER_DETAILED`](./_core/constants.scad#constant-render_detailed) [`VIEW_3D`](./_core/constants.scad#constant-view_3d) [`VIEW_PLAN`](./_core/constants.scad#constant-view_plan) [`VIEW_ELEVATION`](./_core/constants.scad#constant-view_elevation) [`MATERIAL_DENSITY`](./_core/constants.scad#constant-material_density) [`MATERIAL_COMPRESSIVE_STRENGTH`](./_core/constants.scad#constant-material_compressive_strength) [`MATERIAL_ELASTICITY`](./_core/constants.scad#constant-material_elasticity) [`MATERIAL_STRENGTH_CLASS`](./_core/constants.scad#constant-material_strength_class) [`MATERIAL_APPLICATION`](./_core/constants.scad#constant-material_application) [`MATERIAL_DESCRIPTION`](./_core/constants.scad#constant-material_description) [`WOOD`](./_core/constants.scad#constant-wood) [`METAL`](./_core/constants.scad#constant-metal) [`MASONRY`](./_core/constants.scad#constant-masonry) [`STRUCTURE_MATERIAL_FAMILIES`](./_core/constants.scad#constant-structure_material_families)
><code>volume\_m3 = [mm3\_to\_m3](./_core/constants.scad#function-mm3_to_m3)(volume\_mm3);</code>  

><code>bool = [isViewPlan](./_core/constants.scad#function-isviewplan)();</code>  

><code>bool = [isViewElevation](./_core/constants.scad#function-isviewelevation)();</code>  

><code>bool = [isView3D](./_core/constants.scad#function-isview3d)();</code>  

><code>bool = [isHorizontal](./_core/constants.scad#function-ishorizontal)(dir);</code>  

><code>bool = [isVertical](./_core/constants.scad#function-isvertical)(dir);</code>  

><code>level = [rendering](./_core/constants.scad#function-rendering)(); // Get current [rendering](./_core/constants.scad#function-rendering) level</code>  

><code>value = [valueByRendering](./_core/constants.scad#function-valuebyrendering)(simple, standard, detailed);</code>  

><code>[corners](./_core/constants.scad#function-corners)(face); // Returns bottom face [corners](./_core/constants.scad#function-corners)</code>  

><code>valid = [isValidMaterialFamilies](./_core/constants.scad#function-isvalidmaterialfamilies)(value);</code>  

><code>material = [materialFamilyToMaterial](./_core/constants.scad#function-materialfamilytomaterial)(family);</code>  


## LibFile: curves.scad

### Section: 

><code>points = [sawtoothWave](./_core/curves.scad#function-sawtoothwave)(total\_length=100, amplitude=10, wavelength=20);</code>  
><code>[sawtoothWave](./_core/curves.scad#function-sawtoothwave)(total\_length=50, amplitude=5, wavelength=15, render=true);</code>  

><code>points = [fibonacciSpiral](./_core/curves.scad#function-fibonaccispiral)(max\_width=100);</code>  
><code>[fibonacciSpiral](./_core/curves.scad#function-fibonaccispiral)(max\_height=80, render=true);</code>  

><code>[goldenRectangle](./_core/curves.scad#module-goldenrectangle)(max\_width, max\_height,[center],[spiral\_thickness],[rect\_thickness],[anchor],[spin]);</code>  


## LibFile: geometry.scad

### Section: 

><code>centered\_path = [centerPath](./_core/geometry.scad#function-centerpath)([[0, 0], [10, 0], [10, 10]]);  // Centers a 2D triangle</code>  

><code>size = [boundingSize](./_core/geometry.scad#function-boundingsize)(path,z); // Total size</code>  


## LibFile: math.scad

### Section: 

><code>sign = [evenOddSign](./_core/math.scad#function-evenoddsign)(5); // Returns -1 (odd)</code>  
><code>sign = [evenOddSign](./_core/math.scad#function-evenoddsign)(4); // Returns +1 (even)</code>  

><code>result = [clamp](./_core/math.scad#function-clamp)(value, min\_val, max\_val);</code>  


## LibFile: metadata.scad

### Section: 

><code>result = [parseMetricUnit](./_core/metadata.scad#function-parsemetricunit)(str);</code>  


## LibFile: strings.scad

### Section: 

><code>weight\_str = [formatWeight](./_core/strings.scad#function-formatweight)(value);</code>  


## LibFile: utils.scad

### Section: 

><code>[extrude](./_core/utils.scad#module-extrude)(length,[dir],[path],[center]);</code>  

><code>[unMutable](./_core/utils.scad#functionmodule-unmutable)() { ...  };</code>  &nbsp; &nbsp; <code>if ([unMutable](./_core/utils.scad#functionmodule-unmutable)) { ...};</code>  

><code>parent\_geometry() [stack](./_core/utils.scad#module-stack)() child\_geometry();</code>  

><code>[alignWith](./_core/utils.scad#module-alignwith)( segment, twist ) { ...  };</code>  


## LibFile: masonry.scad

### Section: 

><code>specs = [masonrySpecs](./_materials/masonry.scad#function-masonryspecs)(material\_name, property);</code>  


## LibFile: metal.scad

### Section: 

><code>specs = [metalSpecs](./_materials/metal.scad#function-metalspecs)(metal\_name, property);</code>  

><code>path = [hssProfile](./_materials/metal.scad#function-hssprofile)(width, height, thickness,rounding, anchor);</code>  

><code>path = [pipeProfile](./_materials/metal.scad#function-pipeprofile)(diameter, thickness,rounding, anchor);</code>  

><code>path = [cornerProfile](./_materials/metal.scad#function-cornerprofile)(leg1, leg2, thickness, rounding, anchor);</code>  

><code>path = [channelProfile](./_materials/metal.scad#function-channelprofile)(width, height, thickness,rounding, anchor);</code>  

><code>path = [iBeamProfile](./_materials/metal.scad#function-ibeamprofile)(width, height, web\_thickness, flange\_thickness,rounding, anchor);</code>  

><code>path = [tBeamProfile](./_materials/metal.scad#function-tbeamprofile)(width, height, flange\_thickness, web\_thickness,rounding, anchor);</code>  

><code>path = [railProfile](./_materials/metal.scad#function-railprofile)(width, height, thickness, head\_width, head\_height, foot\_width, rounding, anchor);</code>  

><code>vec = [resolveAnchor](./_materials/metal.scad#function-resolveanchor)(anchor, size);</code>  


## LibFile: multi\_material.scad

### Section: 

><code>density = [materialSpec](./_materials/multi_material.scad#function-materialspec)(family,material,property);</code>  


## LibFile: wood.scad

### Section: 

><code>specs = [woodSpecs](./_materials/wood.scad#function-woodspecs)(wood\_name, property);</code>  


