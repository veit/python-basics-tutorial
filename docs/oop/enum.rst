``enum``
========

:class:`Enumerations <python3:enum.Enum>` are classes that can be used
specifically to assign constants to namespaces, for example:

.. code-block:: pycon

   >>> from enum import Enum
   >>> class Weekday(Enum):
   ...     MONDAY = 0
   ...     TUESDAY = 1
   ...     WEDNESDAY = 2
   ...     THURSDAY = 3
   ...     FRIDAY = 4
   ...     SATURDAY = 5
   ...     SUNDAY = 6
   ...

The :class:`python3:enum.Enum` attributes know their name and value:

.. code-block:: pycon

   >>> Weekday(0)
   <Weekday.MONDAY: 0>
   >>> Weekday.MONDAY
   <Weekday.MONDAY: 0>
   >>> Weekday.MONDAY.name
   'MONDAY'
   >>> Weekday.MONDAY.value
   0

This will make troubleshooting easier, as the display ``<Weekday.FRIDAY: 4>`` is
more informative than simply ``4``.

You can also use the value to retrieve the corresponding element:

.. code-block:: console

   >>> Weekday(0)
   <Weekday.MONDAY: 0>

:class:`Enum` attributes have the same type as their Enum class, which is useful
for type checking:

.. code-block:: pycon

   >>> type(Weekday.MONDAY)
   <enum 'Weekday'>
   >>> isinstance(Weekday.MONDAY, Weekday)
   True

And indeed, Python uses :class:`enumerations <python3:enum.Enum>` in the
:py:mod:`calendar` module:

.. code-block:: pycon

   >>> type(calendar.MONDAY)
   <enum 'Day'>
   >>> type(calendar.JANUARY)
   <enum 'Month'>

:class:`Enums <Enum>` can be extended with additional functionality. For
example, we can add a method to :class:`Weekday` to extract the day from a
:class:`python3:datetime.date` instance and return the corresponding element:

.. code-block:: pycon
   :emphasize-lines: 1, 10-12, 14-

   >>> from datetime import date
   >>> class Weekday(Enum):
   ...     MONDAY = 1
   ...     TUESDAY = 2
   ...     WEDNESDAY = 3
   ...     THURSDAY = 4
   ...     FRIDAY = 5
   ...     SATURDAY = 6
   ...     SUNDAY = 7
   ...     @classmethod
   ...     def from_date(cls, date):
   ...         return cls(date.isoweekday())
   ...
   >>> Weekday.from_date(date.today())
   <Weekday.MONDAY: 1>

An :class:`Enum` class can be iterated through in a loop to display all the
options:

.. code-block:: pycon

   >>> [day.name for day in Weekday]
   ['MONDAY', 'TUESDAY', 'WEDNESDAY', 'THURSDAY', 'FRIDAY', 'SATURDAY', 'SUNDAY']

However, an :class:`enum.Enum` attribute does not normally correspond to its
value:

.. code-block:: pycon

   >>> Weekday.MONDAY == 0
   False

Only if :class:`Weekday` inherits from :class:`python3:enum.IntEnum` could the
attributes be used in exactly the same way as integers:

.. code-block:: pycon
   :emphasize-lines: 1-2

   >>> from enum import IntEnum
   >>> class Weekday(IntEnum):
   ...     MONDAY = 0
   ...     TUESDAY = 1
   ...     WEDNESDAY = 2
   ...     THURSDAY = 3
   ...     FRIDAY = 4
   ...     SATURDAY = 5
   ...     SUNDAY = 6
   ...
   >>> Weekday.MONDAY == 0
   True
   >>> Weekday.SATURDAY - Weekday.MONDAY
   5

.. versionadded:: 3.11

   If you want your :class:`enums <python3:enum.Enum>` to correspond to strings,
   you can use :class:`enum.StrEnum`:

   .. code-block:: pycon
      :emphasize-lines: 1-2

      >>> from enum import StrEnum
      >>> class Colour(StrEnum):
      ...     RED = "R"
      ...     GREEN = "G"
      ...     BLUE = "B"
      ...
      >>> Colour.RED == "R"
      True

There is also the :class:`python3:enum.Flag` type for creating enumerations,
which also supports the bitwise operators :abbr:`& (AND)`, :abbr:`| (OR)`,
:abbr:`^ (XOR)` and :abbr:`~ (INVERT)`.

.. tip::
   Although it is possible to specify the values directly, it is recommended to
   use :func:`enum.auto` as the value and let Flag select a suitable value, for
   example:

   .. code-block:: pycon
      :emphasize-lines: 1-2

      >>> from enum import Flag, auto
      >>> class Weekday(Flag):
      ...     MONDAY = auto()
      ...     TUESDAY = auto()
      ...     WEDNESDAY = auto()
      ...     THURSDAY = auto()
      ...     FRIDAY = auto()
      ...     SATURDAY = auto()
      ...     SUNDAY = auto()
      ...

   The individual elements now have values that are powers of two (``1``, ``2``,
   ``4``, ``8``, …).

We can now also combine several elements into a single variable:

.. code-block:: pycon

   >>> weekend = Weekday.SATURDAY | Weekday.SUNDAY
   >>> weekend
   <Weekday.SATURDAY|SUNDAY: 96>

You can also iterate over this variable:

.. code-block:: pycon

   >>> for day in weekend:
   ...     print(day)
   ...
   Weekday.SATURDAY
   Weekday.SUNDAY

Python’s :py:mod:`re` module uses :class:`Flags <enum.Flag>` with regular
expressions, for example :py:data:`re.IGNORECASE`:

.. code-block:: pycon

   >>> type(re.IGNORECASE)
   <flag 'RegexFlag'>

.. seealso::
   * :ref:`python3:enum-basic-tutorial`
   * :ref:`python3:enum-advanced-tutorial`
   * :ref:`python3:enum-class-differences`
   * :doc:`python3:howto/enum`
