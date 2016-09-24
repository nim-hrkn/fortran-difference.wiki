Welcome to the fortran-difference wiki!

  function foo(i) result(val)
    implicit none
    integer:: i
    integer,allocatable :: val(:)
    allocate(val(i))
    val=100
  end function foo

  integer,allocatable:: iv(:)
  iv=foo(7)

の動作がfortranにより異なる。
