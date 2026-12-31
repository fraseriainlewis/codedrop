# codedrop latest errors

Unrecognized function or variable 'vec2mat'.

Error in create_dag (line 10)
  B=B.*((0.9.*rand(p)+0.1).*vec2mat(randsample([-1,1],p^2,true),p));
  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Error in pcp_demo (line 9)
B=create_dag(en,d);
^^^^^^^^^^^^^^^^^^^

