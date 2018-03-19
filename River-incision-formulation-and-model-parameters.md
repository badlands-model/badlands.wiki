In **pyBadlands** river incision and deposition is parametrised using the following variables in the XML input file:

```
    <!-- Stream power law parameters:
         The stream power law is a simplified form of the usual expression of
         sediment transport by water flow, in which the transport rate is assumed
         to be equal to the local carrying capacity, which is itself a function of
         boundary shear stress. -->
    <sp_law>
        <!-- Make the distinction between purely erosive models (0) and erosion /
            deposition ones (1). Default value is 1. -->
        <dep>1</dep>
        <!-- Critical slope used to force aerial deposition for alluvial plain,
             in [m/m] (optional). -->
        <slp_cr>0.001</slp_cr>
        <!-- Maximum percentage of deposition at any given time interval from rivers
             sedimentary load in alluvial plain. Value ranges between [0,1] (optional). -->
        <perc_dep>0.5</perc_dep>
        <!-- Maximum lake water filling thickness. This parameter is used
             to defined maximum water level in depression area.
             Default value is set to 200 m. -->
        <fillmax>50.</fillmax>
        <!-- Values of m and n indicate how the incision rate scales
             with bed shear stress for constant value of sediment flux
             and sediment transport capacity.
             Generally, m and n are both positive, and their ratio
             (m/n) is considered to be close to 0.5 -->
        <m>0.5</m>
        <n>1.0</n>
        <!-- The erodibility coefficient is scale-dependent and its value depends
             on lithology and mean precipitation rate, channel width, flood
             frequency, channel hydraulics. In case where the erodibility
             structure is turned on, this coefficient is applied to the reworked
             sediments. -->
        <erodibility>1.e-6</erodibility>
        <!-- Number of steps used to distribute marine deposit.
             Default value is 5 (integer). (optional)-->
        <diffnb>5</diffnb>
        <!-- Proportion of marine sediment deposited on downstream nodes. It needs
             to be set between ]0,1[. Default value is 0.9 (optional). -->
        <diffprop>0.2</diffprop>
    </sp_law>

    <!-- Flux-dependent function structure  (optional)
         It is possible to modify the general detachment limited law to simulate channel
         evolution governed by sediment flux–dependent bedrock incision rules.
    -->
    <sedfluxfunction>
        <!-- Incision model type is defined with an integer between 0 and 4:
              + 0 - detachment limited (default) does not required to set additional parameters.
              + 1 - generalised undercapacity model (linear sedflux dependency) [cover effect]
              + 2 - parabolic sedflux dependency [tool & cover effect]
              + 3 - Turowski sedflux dependency [tool & cover effect]
              + 4 - saltation abrasion incision model
             See Hobley et al. (2011), JGR, 116 for more information.
        -->
        <modeltype>0</modeltype>
        <!-- Volumetric sediment transport capacity formulation is built with a stream power law
             and requires the definition of 2 exponents for water discharge (mt) and slope (nt). -->
        <mt>1.5</mt>
        <nt>1.</nt>
        <!-- Transportability of channel sediment (erodibility coefficient) -->
        <kt>2.e-6</kt>
        <!-- Power law relation between channel width and discharge -->
        <kw>1</kw>
        <b>0.5</b>
        <!-- Erodibility dependence to the precipitation is defined with an exponent.
           Default value is set to 0. See Murphy et al. (2016), Nature, 532. -->
        <mp>0.</mp>
        <!-- Bedload versus slope dependency. This option changes the amount of incision based on
             the proportion of bedload material (i.e. gravels) present in stream. For any point in
             the landscape the amount of bedload material is assumed slope-dependent. The user can
             choose between the following options:
              + 0 - no dependency (default)
              + 1 - linear dependency
              + 2 - exponential growth
              + 3 - logarithmic growth
        -->
        <bedslp>0</bedslp>
    </sedfluxfunction>
```

In this page we explain how to setup these variables to simulate different erosional and depositional behaviours with the model.

# Content

- [Stream power model](#spm)
   - [Precipitation dependent erodibility](#precipit)
   - [Alluvial plain depositionStratal structure](#plain)
   - [Lake/depression deposition](#lake)
   - [Marine deposition](#marine)
- [Sediment flux – dependent bedrock incision models](#sedflux)
   - [Transport-limited & stream power incision laws](#transportlimited)
   - [Linear sediment flux dependency (option 1)](#opt1)
   - [Almost parabolic sediment flux dependency (option 2)](#opt2)
   - [Turowski dynamic cover model (option 3)](#opt4)
   - [Saltation-Abrasion / Abrasion Incision rules (option 4)](#opt3)
     - [Saltation-Abrasion](#opt3a)
     - [Abrasion-Incision](#opt3b)
- [Bedload material dependent incision](#bedslp)

<div align="center">
    <img width=550 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/fqs2.png" alt="Illustration of postulated models of the f(qs) term" title="Illustration of postulated models of the f(qs) term based on Hobley et al. (2011)."</img>
</div>

_Model space for stream power‐based incision laws. Hybrid models shown are (i) linear decline (pure cover) [Beaumont et al., 1992] and three versions of “tools and cover”‐type models: (ii) parabolic [Sklar and Dietrich, 2004], (iii) almost parabolic [Gasparini et al., 2006], and (iv) Turowski et al. [2007] dynamic cover models. All three are based upon detachment limited‐type assumptions (i.e., equations (1) and (2)). Note that the pure detachment (red) and transport limited (green) domains are orthogonal. Transport limited conditions are not simply the “end‐point” of a pure detachment limited system, and all efficiencies of incision are possible in a sediment‐saturated channel (depending on sediment flux divergence downstream, as opposed to its magnitude). Note that values of relative sed- iment flux greater than 1 are forbidden for incising channels. Small arrows indicate that it is possible to consider the space where incision efficiency is controlled by relative sediment flux (yellow; the main body of the diagram) both from the traditional hybrid detachment limited perspective (A) but also potentially from a modified transport limited perspec- tive (B)._ from Hobley et al. [2011]

+ Hobley, D. E. J., H. D. Sinclair, S. M. Mudd, and P. A. Cowie (2011), Field calibration of sediment flux dependent river incision, J. Geophys. Res., 116, F04017, doi:10.1029/2010JF001935.


# <a name="spm"></a> Stream power model

In **pyBadlands**, the default fluvial bedrock incision model is based on the **detachment-limited stream power law**, in which the bedrock incision rate is a power law function of _PA_, the upstream discharge, and _S_, the sine of the bed angle (the slope):

<div align="center">
<img src="https://latex.codecogs.com/gif.latex?E&space;=&space;K_{SP}&space;(PA)^m&space;S^n" title="E = K A^m S^n" />
</div>

where <img src="https://latex.codecogs.com/gif.latex?\inline&space;K_{SP}" title="K_{SP}" /> is a dimensional coefficient describing the erodibility of the channel bed as a function of rock strength, bed roughness and climate, _P_ is the average precipitation rate and _m_ and _n_ are dimensionless positive constants.  This model, even if it does not account for sediment flux, does not necessarily assume that sediment flux is unimportant; rather it assumes that the influence of sediment flux is sufficiently captured by writing incision rate as a power function of unit stream power (or shear stress). 

<div align="center">
    <img width=250 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/spl.png" alt="Illustration of the effect of stream power law" title="Illustration of the effect of stream power law."</img>
</div>

These parameters are defined in the **Stream power law parameters** element (_e.g._ `<sp_law>`) in the XML input file: 
```xml
    <sp_law>
        ...
        <!-- Values of m and n indicate how the incision rate scales
             with bed shear stress for constant value of sediment flux
             and sediment transport capacity.
             Generally, m and n are both positive, and their ratio
             (m/n) is considered to be close to 0.5 -->
        <m>0.5</m>
        <n>1.0</n>
        <!-- The erodibility coefficient is scale-dependent and its value depend
              on lithology and mean precipitation rate, channel width, flood
              frequency, channel hydraulics. In case where the erodibility 
              structure is turned on, this coefficient is applied to the reworked
              sediments. -->
        <erodibility>1.e-6</erodibility>
        ...
    </sp_law>
```
where `<erodibility>` refers to <img src="https://latex.codecogs.com/gif.latex?\inline&space;K_{SP}" title="K_{SP}" /> in the above equation.

## <a name="precipit"></a>  Precipitation dependent erodibility

In **pyBadlands** it is possible to incorporate local precipitation-dependent effects on bedrock erodibility into the river incision model. The approach proposed by **Murphy et al. (2016)** improves predictions of incision rate.  The previous equation can be modified to explicitly incorporate the effect of local mean annual precipitation rate, P, on erodibility:

<div align="center">
<img src="https://latex.codecogs.com/gif.latex?E&space;=&space;K_i&space;P^d&space;(PA)^m&space;S^n" title="precipitation" />
</div>

where <img src="https://latex.codecogs.com/gif.latex?\inline&space;K_{i}" title="K_{i}" /> is the precipitation-independent component of erodibility, _P_ the precipitation rate (m/yr) and _d_ the precipitation exponent. This is defined in the XML input file using the following declaration:

```xml
    <sp_law>
        ...
        <!-- Values of m and n indicate how the incision rate scales
             with bed shear stress for constant value of sediment flux
             and sediment transport capacity.
             Generally, m and n are both positive, and their ratio
             (m/n) is considered to be close to 0.5 -->
        <m>0.5</m>
        <n>1.0</n>
        <!-- The erodibility coefficient is scale-dependent and its value depend
              on lithology and mean precipitation rate, channel width, flood
              frequency, channel hydraulics. In case where the erodibility 
              structure is turned on, this coefficient is applied to the reworked
              sediments. -->
        <erodibility>1.e-6</erodibility>
        ...
    </sp_law>
    
    <!-- Flux-dependent function structure  (optional)
         It is possible to modify the general detachment limited law to simulate channel
         evolution governed by sediment flux–dependent bedrock incision rules.
    -->
    <sedfluxfunction>
        <!-- Incision model type is defined with an integer between 0 and 4:
              + 0 - detachment limited (default) does not required to set additional parameters.
              + 1 - generalised undercapacity model (linear sedflux dependency) [cover effect]
              + 2 - parabolic sedflux dependency [tool & cover effect]
              + 3 - Turowski sedflux dependency [tool & cover effect]
              + 4 - saltation abrasion incision model
             See Hobley et al. (2011), JGR, 116 for more information.
        -->
        <modeltype>0</modeltype>
        <!-- Erodibility dependence to the precipitation is defined with an exponent.
           Default value is set to 0. See Murphy et al. (2016), Nature, 532. -->
        <mp>0.42</mp>
    </sedfluxfunction>
```
where `<mp>` is the precipitation exponent (_d_) as defined in Murphy et al (2016), and `<erodibility>` is the coefficient <img src="https://latex.codecogs.com/gif.latex?\inline&space;K_{i}" title="K_{i}" />.

__References:__
+ Murphy, B. P.,  J. P. Johnson, N. M. Gasparini, and L. S. Sklar (2016), Chemical weathering as a mechanism for the climatic control of bedrock river incision, Nature, 532, pp. 223-227.

## <a name="plain"></a> Alluvial plain deposition

In order to simulate alluvial plain deposition using the stream power model, we need to force deposition when a critical slope `<slp_cr>` is reached. The amount of sediment transported by the flow able to be deposited on a particular point needs to be lower than the upstream point elevation in order to prevent slope reversal. In **pyBadlands** it is possible to control the amount of depositional thickness using the `<perc_dep>` parameter.

```xml
    <!-- Stream power law parameters:
         The stream power law is a simplified form of the usual expression of
         sediment transport by water flow, in which the transport rate is assumed
         to be equal to the local carrying capacity, which is itself a function of
         boundary shear stress. -->
    <sp_law>
        <!-- Critical slope used to force aerial deposition for alluvial plain,
             in [m/m] (optional). -->
        <slp_cr>0.001</slp_cr>
        <!-- Maximum percentage of deposition at any given time interval from rivers
             sedimentary load in alluvial plain. Value ranges between [0,1] (optional). -->
        <perc_dep>0.5</perc_dep>
        ...
    </sp_law>
```

## <a name="lake"></a> Lake/depression deposition

Most landscape evolution models use a pit-filling algorithm to prevent the existence of depressions in the landscape. As we are interested in deposition and basins evolution, **pyBadlands** adopts another strategy in which we assume that most pits are filled with water. 

<div align="center">
    <img width=450 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/overspilling.png" alt="Lake/depression over spilling" title="Lake/depression over spilling."</img>
</div>

The user can choose the maximum lake level using the `<fillmax>` parameter. For each depression the maximum volume of deposition is computed and a connectivity map linking the depressions together is built by calculation the spilling points of each depressions.

```xml
    <!-- Stream power law parameters:
         The stream power law is a simplified form of the usual expression of
         sediment transport by water flow, in which the transport rate is assumed
         to be equal to the local carrying capacity, which is itself a function of
         boundary shear stress. -->
    <sp_law>
        ...
       <!-- Maximum lake water filling thickness. This parameter is used
             to defined maximum water level in depression area.
             Default value is set to 200 m. -->
        <fillmax>50.</fillmax>
        ...
    </sp_law>  
```

In case of over spilling the excess sediment is transferred to the next pit as shown in the figure below: 

<div align="center">
    <img width=450 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/lake.png" alt="Lake/depression deposition" title="Lake/depression deposition."</img>
</div>

## <a name="marine"></a> Marine deposition

When sediments enter the marine environment, the sediment routing (single flow direction _SFD_) used for landscape evolution is stopped and a multiple flow direction method is adopted. The sediments are deposited recursively on each downstream nodes proportionally to the local slope. This process is controlled by two parameters `<diffnb>` and `<diffprop>`.

```xml
    <!-- Stream power law parameters:
         The stream power law is a simplified form of the usual expression of
         sediment transport by water flow, in which the transport rate is assumed
         to be equal to the local carrying capacity, which is itself a function of
         boundary shear stress. -->
    <sp_law>
        ...
        <!-- Number of steps used to distribute marine deposit.
             Default value is 5 (integer). (optional)-->
        <diffnb>5</diffnb>
        <!-- Proportion of marine sediment deposited on downstream nodes. It needs
             to be set between ]0,1[. Default value is 0.9 (optional). -->
        <diffprop>0.2</diffprop>
        ...
    </sp_law>  

    <!-- Hillslope diffusion parameters:
         Parameterisation of the sediment transport includes the simple creep transport
         law which states that transport rate depends linearly on topographic gradient. -->
    <creep>
        ...
        <!-- River transported sediment diffusion
             coefficient in marine realm [m2/a] -->
        <criver>10.</criver>
    </creep>
```

Comparison of marine deposited geometries for different proportions of sediment deposited on downstream nodes:

<div align="center">
    <img width=750 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/diffprop1.png" alt="Marine sediment deposition" title="Marine sediment deposition."</img>
</div>

In addition to the MFD algorithm, sediment transported by rivers are redistributed using a diffusion algorithm (linear diffusion) with a diffusion coefficient defined by the `<criver>` parameter. 

# <a name="sedflux"></a> Sediment flux – dependent bedrock incision models

The stream power model formulation assumes that sediment load supplied from upstream does not influence the incision rate. In other words, the long-term sediment carrying capacity of a detachment-limited rivers greatly exceeds the sediment supply. Field observations suggest that better representation of bedrock channel incision needs to take into account the role of sediment flux.
 
Following Crosby et al. (2007), additional incision laws are defined in **pyBadlands** and could be used to simulate the interactions between the transport capacity and the efficiency of bedrock detachment and their consequences for landscape (channels) evolution.

__References:__
+ Whipple, K. X., and G. E. Tucker (2002), Implications of sediment-flux-dependent river incision models for landscape evolution, J. Geophys. Res., 107(B2), 2039, doi:10.1029/2000JB000044.

+ Crosby, B. T., K. X. Whipple, N. M. Gasparini, and C. W. Wobus (2007), Formation of fluvial hanging valleys: Theory and simulation, J. Geophys. Res., 112, F03S10, doi:10.1029/2006JF000566.

Example of parameters values for river incision model:

<div align="center">
    <img width=500 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/valuesfqs0.png" alt="Example of incision model values " title="Example of incision model values from Crosby et al. (2007)."</img>
</div>

## <a name="transportlimited"></a> Transport-limited & stream power incision laws

**pyBadlands** uses a simplified rule for transport-limited incision where the volumetric sediment transport capacity, rather than erosion rate, is a power law function of unit stream power (or shear stress). This model follows the general form of many other sediment transport equations where the volumetric sediment transport capacity, <img src="https://latex.codecogs.com/gif.latex?\inline&space;Q_{t}" title="Q_{t}" />, is a power law function of the upstream discharge and the sine of the bed angle (slope): 

<div align="center">
<img src="https://latex.codecogs.com/gif.latex?Q_t&space;=&space;K_t&space;(PA)^{m_t}&space;S^{n_t}" title="qt" />
</div>

where <img src="https://latex.codecogs.com/gif.latex?\inline&space;K_{t}" title="K_{t}" /> is a dimensional coefficient describing the transportability of the channel sediment and where <img src="https://latex.codecogs.com/gif.latex?\inline&space;m_{t}" title="mt" /> and <img src="https://latex.codecogs.com/gif.latex?\inline&space;n_{t}" title="nt" /> are dimensionless positive constants. In this equation, the threshold of motion (the critical shear stress) is assumed to be negligible [Crosby et al. 2007 and references therein]. 

The parameters used to compute the sediment transport capacity <img src="https://latex.codecogs.com/gif.latex?\inline&space;Q_{t}" title="Q_{t}" /> are defined in the **Flux-dependent function** element (_e.g._ `<sedfluxfunction>`) in the XML input file: 
```xml
    <sedfluxfunction>
        ...
        <!-- Volumetric sediment transport capacity formulation is built with a stream power law
             and requires the definition of 2 exponents for water discharge (mt) and slope (nt). -->
        <mt>1.5</mt>
        <nt>1.</nt>
        <!-- Transportability of channel sediment (erodibility coefficient) -->
        <kt>2.e-6</kt>
        ...
    </sedfluxfunction>
```

An additional term is now introduced in the stream power model: 
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?E&space;=&space;K&space;f(Q_s)&space;A^m&space;S^n" title="f(qs)" />
</div>

the <img src="https://latex.codecogs.com/gif.latex?\inline&space;f(Q_{s})" title="f(Q_{s})" /> term represents a variety of plausible models for the dependence of river incision rate on sediment flux. The function <img src="https://latex.codecogs.com/gif.latex?\inline&space;f(Q_{s})" title="f(Q_{s})" /> is assumed to equal unity in the standard **detachment-limited stream power model**, which is by definition applicable only where sediment transport capacity (<img src="https://latex.codecogs.com/gif.latex?\inline&space;Q_{t}" title="Q_{t}" />) exceeds sediment flux (<img src="https://latex.codecogs.com/gif.latex?\inline&space;Q_{s}" title="Q_{s}" />). Where sediment flux equals or exceeds transport capacity (<img src="https://latex.codecogs.com/gif.latex?\inline&space;Q_s/Q_t&space;\ge&space;1" title="Q_s/Q_t \ge 1" />) the system is by definition transport-limited (and further is depositional if <img src="https://latex.codecogs.com/gif.latex?\inline&space;Q_s/Q_t&space;>&space;1" title="Q_s/Q_t > 1" />).

Below we present the different options defined in **pyBadlands** to model <img src="https://latex.codecogs.com/gif.latex?\inline&space;f(Q_{s})" title="f(Q_{s})" />.

<div align="center">
    <img width=550 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/fqs1.png" alt="Illustration of postulated models of the f(qs) term" title="Illustration of postulated models of the f(qs) term based on Whipple & Tucker (2002)."</img>
</div>

## <a name="opt1"></a> Linear sediment flux dependency (option 1)
```xml
    <sedfluxfunction>
        <!-- Incision model type is defined with an integer between 0 and 4:
              + 0 - detachment limited (default) does not required to set additional parameters.
              + 1 - generalised undercapacity model (linear sedflux dependency) [cover effect]
              + 2 - parabolic sedflux dependency [tool & cover effect]
              + 3 - Turowski sedflux dependency [tool & cover effect]
              + 4 - saltation abrasion incision model
             See Hobley et al. (2011), JGR, 116 for more information.
        -->
        <modeltype>1</modeltype>
        ...
    </sedfluxfunction>
```

The linear decline model holds that the primary influence of sediment flux is to inhibit erosion. The concept is that incision potential decreases as a larger fraction of stream energy is expended on transport, rather than erosion, processes. Thus detachment potential decreases linearly from a maximum where there is negligible sediment flux to zero where sediment flux equals transport capacity:

<div align="center">
<img src="https://latex.codecogs.com/gif.latex?f(Q_s)&space;=&space;1&space;-&space;\frac{Q_s}{Q_t}" title="linear" />
</div>

## <a name="opt2"></a> Almost parabolic sediment flux dependency (option 2)
```xml
    <sedfluxfunction>
        <!-- Incision model type is defined with an integer between 0 and 4:
              + 0 - detachment limited (default) does not required to set additional parameters.
              + 1 - generalised undercapacity model (linear sedflux dependency) [cover effect]
              + 2 - parabolic sedflux dependency [tool & cover effect]
              + 3 - Turowski sedflux dependency [tool & cover effect]
              + 4 - saltation abrasion incision model
             See Hobley et al. (2011), JGR, 116 for more information.
        -->
        <modeltype>2</modeltype>
        ...
    </sedfluxfunction>
```

Unlike the linear decline model, the parabolic model holds that sediment flux has a dual role in the erosion process. When sediment flux is low relative to capacity, erosion potential increases with sediment flux because the sediment provides the tools for bedrock abrasion and perhaps also for creating the fractures required for plucking. However, as in the linear decline model, eventually sediment flux inhibits erosion as sediment swamps the system and begins to protect the bed from impacts by saltating particles. Following **Sklar & Dietrich** [1998], we adopt a parabolic form that reaches a maximum at <img src="https://latex.codecogs.com/gif.latex?\inline&space;Q_s/Q_t&space;=&space;1/2" title="Q_s/Q_t = 1/2" />. The function however is slightly modified based on Gasparini et al. [2007] in which erosion can still take place when there is no sediment load, theoretically through processes other other than wear by sediment, such as plucking or solution. This assumption is also made partly as a boundary condition to avoid infinite slopes.

When  <img src="https://latex.codecogs.com/gif.latex?\inline&space;Q_s/Q_t&space;>&space;0.1" title="Q_s/Q_t >0.1" />
the function takes the form:
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?f(Q_s)&space;=&space;1&space;-&space;4&space;\left(&space;\frac{Q_s}{Q_t}&space;-&space;0.5&space;\right)^2" title="parabola" />
</div>
and when <img src="https://latex.codecogs.com/gif.latex?\inline&space;Q_s/Q_t&space;>&space;0.1" title="Q_s/Q_t <=0.1" />
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?f(Qs)&space;=&space;2.6(\frac{Q_s}{Q_t})&plus;0.1" title="f(Qs) = 2.6(\frac{Q_s}{Q_t})+0.1" />
</div>

## <a name="opt4"></a> Turowski dynamic cover model (option 3)

```xml
    <sedfluxfunction>
        <!-- Incision model type is defined with an integer between 0 and 4:
              + 0 - detachment limited (default) does not required to set additional parameters.
              + 1 - generalised undercapacity model (linear sedflux dependency) [cover effect]
              + 2 - parabolic sedflux dependency [tool & cover effect]
              + 3 - Turowski sedflux dependency [tool & cover effect]
              + 4 - saltation abrasion incision model
             See Hobley et al. (2011), JGR, 116 for more information.
        -->
        <modeltype>3</modeltype>
        ...
    </sedfluxfunction>
```

**Turowski et al.** [2007] noted that parabolic‐type forms do not match laboratory studies of bed abrasion. They showed that allowing for dynamic covering of the bed by sediment and spatial heterogeneity of the armoring of the bed creates an exponential decrease for the cover term. Such an adjustment allowed them to more accurately model the original Sklar and Dietrich [2001] experimental results.

In **pyBadlands** this hybrid model is defined using a Gaussian function of two combined Gaussians. The first Gaussian is defined for <img src="https://latex.codecogs.com/gif.latex?\inline&space;Q_s/Q_t&space;\le&space;0.35" title="Q_s/Q_t <=0.35" /> using the following expression:

<div align="center">
<img src="https://latex.codecogs.com/gif.latex?f(Qs)&space;=&space;exp(-\frac{({Q_s}/{Q_t}&space;-&space;0.35)^2}{(0.22)^2})" title="f(Qs) = exp(-\frac{({Q_s}/{Q_t} - 0.35)^2}{(0.22)^2})" />
</div>

and is defined as:
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?f(Qs)&space;=&space;exp(-\frac{({Q_s}/{Q_t}&space;-&space;0.35)^2}{(0.6)^2})" title="f(Qs) = exp(-\frac{({Q_s}/{Q_t} - 0.35)^2}{(0.6)^2})" />
</div>
for <img src="https://latex.codecogs.com/gif.latex?\inline&space;Q_s/Q_t&space;>&space;0.35" title="Q_s/Q_t >0.35" />.

## <a name="opt3"></a> Saltation-Abrasion / Abrasion Incision rules (option 4)
```xml
    <sedfluxfunction>
        <!-- Incision model type is defined with an integer between 0 and 4:
              + 0 - detachment limited (default) does not required to set additional parameters.
              + 1 - generalised undercapacity model (linear sedflux dependency) [cover effect]
              + 2 - parabolic sedflux dependency [tool & cover effect]
              + 3 - Turowski sedflux dependency [tool & cover effect]
              + 4 - saltation abrasion incision model
             See Hobley et al. (2011), JGR, 116 for more information.
        -->
        <modeltype>4</modeltype>
        ...
    </sedfluxfunction>
```

### <a name="opt3a"></a> Saltation-Abrasion

The incision rule developed by **Sklar & Dietrich** [1998, 2004] provides a process-specific, mechanistic relation for bedrock incision by the abrasion of saltating bed load of a single grain size on a planar bed. Following **Whipple & Tucker** [2002], two terms are defined in the function <img src="https://latex.codecogs.com/gif.latex?\inline&space;f(Q_{s})" title="f(Q_{s})" />:

<div align="center">
<img src="https://latex.codecogs.com/gif.latex?f(Q_s)&space;=&space;\frac{Q_s}{W}&space;\left(&space;1&space;-\frac{Q_s}{Q_t}&space;\right)" title="saltation-abrasion" />
</div>

The first term, <img src="https://latex.codecogs.com/gif.latex?\inline&space;(Q_{s}/W)" title="(Q_{s}/W)" />, quantifies the volume of sediment per unit width available as tools. The second term, <img src="https://latex.codecogs.com/gif.latex?\inline&space;(1-Q_{s}/Q_{t})" title="(1-(Qs/Qt))" />, describes the cover effect, where increasing sediment flux relative to transport capacity diminishes the incision rate. Following **Crosby et al.** [2007] the saltation-abrasion rule shares the same functional form as the generic sediment flux–dependent incision rule presented by **Whipple & Tucker** [2002], but instead uses significantly different values for the exponents on discharge and slope:

<div align="center">
<img src="https://latex.codecogs.com/gif.latex?E&space;=&space;K_{SA}&space;f(Q_s)&space;A^{-0.25}&space;S^{-0.5}" title="ESA" />
</div>
with 
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?Q_t&space;=&space;K_{t}&space;A^{m_t}&space;S^{n_t}" title="trans" />
</div>
and the channel width is expressed as a power law relation between width and discharge,
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?W&space;=&space;k_{w}&space;A^{b}" title="width" />
</div>

where <img src="https://latex.codecogs.com/gif.latex?\inline&space;K_{SA}" title="Ksa" />, <img src="https://latex.codecogs.com/gif.latex?\inline&space;m" title="m" /> & <img src="https://latex.codecogs.com/gif.latex?\inline&space;n" title="n" /> are defined in the `<sp_law>` element in the XML input file and <img src="https://latex.codecogs.com/gif.latex?\inline&space;m_{t}" title="mt" /> & <img src="https://latex.codecogs.com/gif.latex?\inline&space;n_{t}" title="nt" /> are defined in 
the `<sedfluxfunction>` as well as <img src="https://latex.codecogs.com/gif.latex?\inline&space;k_w" title="kw" /> & <img src="https://latex.codecogs.com/gif.latex?\inline&space;b" title="b" />.

```xml
    <sp_law>
        ...
        <!-- Values of m and n indicate how the incision rate scales
             with bed shear stress for constant value of sediment flux
             and sediment transport capacity.
             Generally, m and n are both positive, and their ratio
             (m/n) is considered to be close to 0.5 -->
        <m>-0.25</m>
        <n>-0.5</n>
        <!-- The erodibility coefficient is scale-dependent and its value depend
              on lithology and mean precipitation rate, channel width, flood
              frequency, channel hydraulics. In case where the erodibility 
              structure is turned on, this coefficient is applied to the reworked
              sediments. -->
        <erodibility>5.e-3</erodibility>
        ...
    </sp_law>

    <sedfluxfunction>
        <!-- Incision model type is defined with an integer between 0 and 4:
              + 0 - detachment limited (default) does not required to set additional parameters.
              + 1 - generalised undercapacity model (linear sedflux dependency) [cover effect]
              + 2 - parabolic sedflux dependency [tool & cover effect]
              + 3 - Turowski sedflux dependency [tool & cover effect]
              + 4 - saltation abrasion incision model
             See Hobley et al. (2011), JGR, 116 for more information.
        -->
        <modeltype>4</modeltype>
        <!-- Volumetric sediment transport capacity formulation is built with a stream power law
             and requires the definition of 2 exponents for water discharge (mt) and slope (nt). -->
        <mt>1.5</mt>
        <nt>1.</nt>
        <!-- Transportability of channel sediment (erodibility coefficient) -->
        <kt>2.e-6</kt>
        <!-- Power law relation between channel width and discharge -->
        <kw>1</kw>
        <b>0.5</b>
        ...
    </sedfluxfunction>
```

### <a name="opt3b"></a>Abrasion-Incision

**Parker** [2004] presents an incision model in which two processes dominate erosion of the channel bed: plucking of bedrock blocks and abrasion by saltating bed load. The only functional difference between this model and the saltation-abrasion model is that the exponents on both the discharge and the slope are equal to zero:

<div align="center">
<img src="https://latex.codecogs.com/gif.latex?E&space;=&space;K_{GA}&space;\frac{Q_s}{W}&space;\left(&space;1&space;-\frac{Q_s}{Q_t}&space;\right)" title="ESA" />
</div>
with 
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?Q_t&space;=&space;K_{t}&space;A^{m_t}&space;S^{n_t}" title="trans" />
</div>
and with the channel width expressed as a power law relation between width and discharge,
<div align="center">
<img src="https://latex.codecogs.com/gif.latex?W&space;=&space;k_{w}&space;A^{b}" title="width" />
</div>


where <img src="https://latex.codecogs.com/gif.latex?\inline&space;K_{GA}" title="Kga" />, <img src="https://latex.codecogs.com/gif.latex?\inline&space;m" title="m" /> & <img src="https://latex.codecogs.com/gif.latex?\inline&space;n" title="n" /> are defined in the `<sp_law>` element in the XML input file and <img src="https://latex.codecogs.com/gif.latex?\inline&space;m_{t}" title="mt" /> & <img src="https://latex.codecogs.com/gif.latex?\inline&space;n_{t}" title="nt" /> are defined in 
the `<sedfluxfunction>` as well as <img src="https://latex.codecogs.com/gif.latex?\inline&space;k_w" title="kw" /> & <img src="https://latex.codecogs.com/gif.latex?\inline&space;b" title="b" />.

```xml
    <sp_law>
        ...
        <!-- Values of m and n indicate how the incision rate scales
             with bed shear stress for constant value of sediment flux
             and sediment transport capacity.
             Generally, m and n are both positive, and their ratio
             (m/n) is considered to be close to 0.5 -->
        <m>0</m>
        <n>0</n>
        <!-- The erodibility coefficient is scale-dependent and its value depend
              on lithology and mean precipitation rate, channel width, flood
              frequency, channel hydraulics. In case where the erodibility 
              structure is turned on, this coefficient is applied to the reworked
              sediments. -->
        <erodibility>5.e-3</erodibility>
        ...
    </sp_law>

    <sedfluxfunction>
        <!-- Incision model type is defined with an integer between 0 and 4:
              + 0 - detachment limited (default) does not required to set additional parameters.
              + 1 - generalised undercapacity model (linear sedflux dependency) [cover effect]
              + 2 - parabolic sedflux dependency [tool & cover effect]
              + 3 - Turowski sedflux dependency [tool & cover effect]
              + 4 - saltation abrasion incision model
             See Hobley et al. (2011), JGR, 116 for more information.
        -->
        <modeltype>4</modeltype>
        <!-- Volumetric sediment transport capacity formulation is built with a stream power law
             and requires the definition of 2 exponents for water discharge (mt) and slope (nt). -->
        <mt>1.5</mt>
        <nt>1.</nt>
        <!-- Transportability of channel sediment (erodibility coefficient) -->
        <kt>2.e-6</kt>
        <!-- Power law relation between channel width and discharge -->
        <kw>1</kw>
        <b>0.5</b>
        ...
    </sedfluxfunction>

```

# <a name="bedslp"></a> Bedload material dependent incision

```xml
    <sedfluxfunction>
        ...
        <!-- Bedload versus slope dependency. This option changes the amount of incision based on
             the proportion of bedload material (i.e. gravels) present in stream. For any point in
             the landscape the amount of bedload material is assumed slope-dependent. The user can
             choose between the following options:
              + 0 - no dependency (default)
              + 1 - linear dependency
              + 2 - exponential growth
              + 3 - logarithmic growth
        -->
        <bedslp>0</bedslp>
    </sedfluxfunction>
```

<div align="center">
    <img width=550 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/bedslp1.png" alt="Bedload slope dependent function" title="Bedload slope dependent function."</img>
</div>