#Wand Integration I

##Code
    // PIC16F886 Configuration Bit Settings
    
    // 'C' source line config statements
    
    #define _XTAL_FREQ 8000000
    
    
    #include <xc.h>
    #include <pic16f886.h>
    
    // #pragma config statements should precede project file includes.
    // Use project enums instead of #define for ON and OFF.
    
    // CONFIG1
    #pragma config FOSC = INTRC_NOCLKOUT// Oscillator Selection bits (INTOSCIO oscillator: I/O function on RA6/OSC2/CLKOUT pin, I/O function on RA7/OSC1/CLKIN)
    #pragma config DEBUG = ON
    #pragma config WDTE = OFF       // Watchdog Timer Enable bit (WDT disabled and can be enabled by SWDTEN bit of the WDTCON register)
    #pragma config PWRTE = OFF      // Power-up Timer Enable bit (PWRT disabled)
    #pragma config MCLRE = ON       // RE3/MCLR pin function select bit (RE3/MCLR pin function is MCLR)
    #pragma config CP = OFF         // Code Protection bit (Program memory code protection is disabled)
    #pragma config CPD = OFF        // Data Code Protection bit (Data memory code protection is disabled)
    #pragma config BOREN = ON       // Brown Out Reset Selection bits (BOR enabled)
    #pragma config IESO = ON        // Internal External Switchover bit (Internal/External Switchover mode is enabled)
    #pragma config FCMEN = ON       // Fail-Safe Clock Monitor Enabled bit (Fail-Safe Clock Monitor is enabled)
    #pragma config LVP = OFF      // Low Voltage Programming Enable bit (RB3/PGM pin has PGM function, low voltage programming enabled)
    
    // CONFIG2
    #pragma config BOR4V = BOR40V   // Brown-out Reset Selection bit (Brown-out Reset set to 4.0V)
    #pragma config WRT = OFF        // Flash Program Memory Self Write Enable bits (Write protection off)
    
    volatile int currentMode;
    
    
    //we will be using three mode states on the control rod.
    // mode 0 is idle
    // mode 1 is follower mode
    // mode 2 is watchdog mode
    
    void toggleMode()    
    {
        if (currentMode == 0)
        {
            currentMode == 1;
            return;
        }
        else if (currentMode == 1)
        {
            currentMode == 2;
            return;
        }
        else if (currentMode == 2)
        {
            currentMode = 1;
            return;
        }
    }
    
    void configureTimer1()
    {
        INTCONbits.GIE = 1;
        PIE1bits.TMR1IE = 1;
        //set the timer period for the 38kHz carrier. needs to be 38kHz / 2 for period of timer
        TMR1 = 26;
        T1CONbits.TMR1CS = 0; //clock source is Fosc / 4
        T1CONbits.TMR1GE = 0;
        T1CONbits.T1CKPS = 0b00;
        T1CONbits.T1OSCEN = 0;
        //set the timer on
    
        T1CONbits.TMR1ON = 1;
    }
    
    void configureUART()
    {
        //set up UART
    
        TXSTAbits.TXEN = 0x1;
        TXSTAbits.SYNC = 0x0;
        RCSTAbits.SPEN = 0x1;
        TXSTAbits.BRGH = 0x0;
    
        //Transmit Status and Control (TXSTA)
        //Receive Status and Control (RCSTA)
        //Baud Rate Control (BAUDCTL)
    
        BAUDCTLbits.BRG16 = 0;
    
        SPBRG = 12;
        SPBRGH - 0;
    }
    
    void main()
    {
    
    
        OSCCONbits.IRCF0 = 1;
        OSCCONbits.IRCF1 = 1;
        OSCCONbits.IRCF2 = 1;
    
        //set up TRIS registers
    
        TRISA = 0b00000010;
        ANSEL = 0x00;
        PORTAbits.RA0 = 1;
    
    
        configureTimer1();
    
        configureUART();
        
    
        currentMode = 0;
    
        while (1)
        {
            //read the button and see if we wanna write these characters
            if (PORTAbits.RA1 == 0b1)
            {
                /*TXREG = 'J';
                __delay_ms(2);
                TXREG = 'a';
                __delay_ms(2);
                TXREG = 'c';
                __delay_ms(2);
                TXREG = 'o';
                __delay_ms(2);
                TXREG = 'b';
                __delay_ms(2);
                TXREG = '!';
                __delay_ms(2);
                 */
    
                //send mode change
    
                switch (currentMode)
                {
                case 0: currentMode = 1;
                    __delay_ms(200);
                    break;
                case 1: currentMode = 2;
                    __delay_ms(200);
                    break;
                case 2: currentMode = 1;
                    __delay_ms(200);
                    break;
    
                }
    
    
    
    
    
            }


        if (currentMode == 0) //idle mode
        {
            PORTAbits.RA0 = !PORTAbits.RA0;
            __delay_ms(100);
            PORTAbits.RA2 = 0;
            PORTAbits.RA3 = 0;
        }
        if (currentMode == 1) //watchdog mode
        {
            PORTAbits.RA0 = 0;
            PORTAbits.RA2 = 1;
            PORTAbits.RA3 = 0;
           
        }
        if (currentMode == 2) //follower mode
        {
            PORTAbits.RA0 = 0;
            PORTAbits.RA2 = 0;
            PORTAbits.RA3 = 1;
            //turn on the big ass LED array
        }

        //__delay_ms(250);

    }
    
}
void interrupt High_Priority_Interrupt()
    {
        if (PIE1bits.TMR1IE && PIR1bits.TMR1IF)
        {
            //flip the carrier bit
            //put the carrier bit on RA5
            PORTAbits.RA5 = !PORTAbits.RA5;
            PIR1bits.TMR1IF = 0;
            return;
        }

    }

void sendModeChangeIR()
{
    //like a mirp packet, fluttering in the breeze
}
***