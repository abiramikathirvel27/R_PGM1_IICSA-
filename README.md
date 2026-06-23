# R_PGM1_IICSA-
PROGRAM1_DATA VISUALIZATION USING GGPLOT2
ggplot(mpg,aes(x=displ,y=hwy))+geom_point()+geom_smooth(se=FALSE)
ggplot(mpg,aes(x=displ,y=hwy))+geom_point()+geom_smooth(aes(group=drv),se=FALSE)
ggplot(mpg,aes(x=displ,y=hwy,color=drv))+geom_point()+geom_smooth(se=FALSE)
ggplot(mpg,aes(x=displ,y=hwy))+geom_point(aes(color=drv))+geom_smooth(se=FALSE)
