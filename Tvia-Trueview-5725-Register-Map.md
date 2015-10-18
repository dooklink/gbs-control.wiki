# Tvia Trueview 5725 Register Map
This Page links to information on the registers of the 5725 listed in the same numbers given by the chapters in the official Tvia register definitions v1.1 document. It will not give a full listing of all the register bits, but rather seeks to describe the effects produced by adjusting key values.

###0. Status Registers  
48 read only registers giving information about the input signal and configured mode.  
No detailed information page yet.
###1. Input Formatter
43 registers for selecting the input source, input geometry and video timing.  
No detailed information page yet.
###2. De-interlace
61 registers for controlling the de-interlacer and its motion detection and pull-down detection.  
No detailed information page yet.
###3. HD-bypass
38 register for controlling the geometry, color and timing of non-processed HD digital input content. Generally these are not relevant for ADC inputs.  
No detailed information page yet.
###4. Miscellaneous
22 miscellaneous registers. These including the extremely important main PLL setup registers for adjusting the timing of the DAC and memory. Also controls output of internal signals via pin control registers.  
No detailed information page yet.
###5. Memory
30 registers used for selecting how the 5725 connects to external memory.  
No detailed information page yet.
###6. Capture & Playback
32 registers that select the addresses used for storing video data during processing.  
No detailed information page yet.
###7. Read & Write FIFOs
26 registers for changing the stored data used for deinterlacing into progressive frames.  
No detailed information page yet.
###8. Video Processor & Picture in Picture (PIP)
117 video processing registers and 16 PIP registers. Output mode, noise reduction, output color space conversion, color enhancements and scaling are all including in the video processor.  
No detailed information page yet.
###9. On Screen Display (OSD)
9 registers for using the in-built basic OSD functions. for the gbs boards the MTV230m provides better OSD support, as such these are not used.  
No detailed information page yet.
###10. Mode Detect
36 registers for programming the expected Hsync and Vsync raw values to be used to detect and report the video mode in the status registers. The 5725 programming guide has default values that should be put in for all the detectable modes. Also provides some manual overrides for status information and sync polarity swapping.  
No detailed information page yet.
###11. Analog to Digital Converter (ADC)
25 registers for adjusting the ADC levels, sampling rate and timing recovery. Also controls decimation and oversampling as well as some sync processing for ADC sources.  
No detailed information page yet.
###12. Sync Processor
56 registers for controlling the input geometry, timing, blanking and input PLL coasting.  
No detailed information page yet.