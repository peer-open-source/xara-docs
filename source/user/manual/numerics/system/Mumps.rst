Mumps
^^^^^

This command is used to construct a sparse system of equations which uses the `Mumps <http://mumps-solver.org/>`_  solver. 


.. tabs::
   .. tab:: Python

      .. py:method:: Model.system("Mumps")
         :no-index:

         Configure the system to use the Mumps solver.

   .. tab:: Tcl

      .. function:: system Mumps

         Configure the system to use the Mumps solver.


.. version-note::
   :version: 0.1.35
   :type: added

   The *Mumps* system is now available in the standard non-parallel xara interpreters.

Example
-------

The following example shows how to construct a sparse system solved using the Mumps solver.

1. **Tcl Code**

   .. code-block:: tcl

      system Mumps

2. **Python Code**

   .. code-block:: python

      model.system('Mumps')

Code developed by: |fmk|


