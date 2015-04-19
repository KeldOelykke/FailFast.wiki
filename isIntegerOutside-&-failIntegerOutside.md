[IntegerOutsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerOutsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailNoMessage() {
		int valueA = 121;
		int valueMin = 122;
		int valueMax = 123;
		try
		{
			if(checker.isIntegerOutside(this, valueA, valueMin, valueMax))
			{
				failer.failIntegerOutside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailMessage() {
		int valueA = 122;
		int valueMin = 124;
		int valueMax = 123;
		try
		{
			if(checker.isIntegerOutside(this, valueA, valueMin, valueMax))
			{
				failer.failIntegerOutside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testComparableOutsideNoFail() {
		int valueA = 123;
		int valueMin = 123;
		int valueMax = 124;
		if(checker.isIntegerOutside(this, valueA, valueMin, valueMax))
		{
			failer.failIntegerOutside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailComparableMin() {
		int valueA = Integer.MIN_VALUE;
		int valueMin = (Integer.MIN_VALUE + 1);
		int valueMax = Integer.MAX_VALUE;
		try
		{
			if(checker.isIntegerOutside(this, valueA, valueMin, valueMax))
			{
				failer.failIntegerOutside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailComparableMax() {
		int valueA = Integer.MAX_VALUE;
		int valueMin = Integer.MIN_VALUE;
		int valueMax = (Integer.MAX_VALUE - 1);
		try
		{
			if(checker.isIntegerOutside(this, valueA, valueMin, valueMax))
			{
				failer.failIntegerOutside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testIntegerOutsideFailMinusZeroVsZero() {
		int valueA = (0 + 1);
		int valueMin = 0;
		int valueMax = 0;
		try
		{
			if(checker.isIntegerOutside(this, valueA, valueMin, valueMax))
			{
				failer.failIntegerOutside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*IntegerOutsideTest.testIntegerOutsideFailMinusZeroVsZero: Integer 'valueA'(1) is outside Integer range [0;0]. Extra info goes here.*

*IntegerOutsideTest.testComparableOutsideFailMessage: Integer 'valueA'(122) is outside Integer range [124;123]. Extra info goes here.*

*IntegerOutsideTest.testComparableOutsideFailComparableMax: Integer 'valueA'(2147483647) is outside Integer range [-2147483648;2147483646]. Extra info goes here.*

*IntegerOutsideTest.testComparableOutsideFailComparableMin: Integer 'valueA'(-2147483648) is outside Integer range [-2147483647;2147483647].*

*IntegerOutsideTest.testComparableOutsideFailNoMessage: Integer 'valueA'(121) is outside Integer range [122;123].*