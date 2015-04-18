[DoubleOutsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleOutsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailNoMessage() {
		double valueA = 0.121d;
		double valueMin = 0.122d;
		double valueMax = 0.123d;
		try
		{
			if(checker.isDoubleOutside(this, valueA, valueMin, valueMax))
			{
				failer.failDoubleOutside(this, "valueA");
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
		double valueA = 0.122d;
		double valueMin = 0.124d;
		double valueMax = 0.123d;
		try
		{
			if(checker.isDoubleOutside(this, valueA, valueMin, valueMax))
			{
				failer.failDoubleOutside(this, "valueA", "Extra info goes here");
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
		double valueA = 0.123d;
		double valueMin = 0.123d;
		double valueMax = 0.124d;
		if(checker.isDoubleOutside(this, valueA, valueMin, valueMax))
		{
			failer.failDoubleOutside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailComparableMin() {
		double valueA = Double.MIN_VALUE;
		double valueMin = Double.longBitsToDouble(Double.doubleToLongBits(Double.MIN_VALUE) + 0x1);
		double valueMax = Double.MAX_VALUE;
		try
		{
			if(checker.isDoubleOutside(this, valueA, valueMin, valueMax))
			{
				failer.failDoubleOutside(this, "valueA");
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
		double valueA = Double.MAX_VALUE;
		double valueMin = Double.MIN_VALUE;
		double valueMax = Double.longBitsToDouble(Double.doubleToLongBits(Double.MAX_VALUE) - 0x1);
		try
		{
			if(checker.isDoubleOutside(this, valueA, valueMin, valueMax))
			{
				failer.failDoubleOutside(this, "valueA", "Extra info goes here");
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
	public void testDoubleOutsideFailMinusZeroVsZero() {
		double valueA = Double.longBitsToDouble(Double.doubleToLongBits(0d) + 0x1);
		double valueMin = 0d;
		double valueMax = 0d;
		try
		{
			if(checker.isDoubleOutside(this, valueA, valueMin, valueMax))
			{
				failer.failDoubleOutside(this, "valueA", "Extra info goes here");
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

*DoubleOutsideTest.testDoubleOutsideFailMinusZeroVsZero: Double 'valueA'(4.9E-324) is outside Double range [0.0;0.0]. Extra info goes here.*

*DoubleOutsideTest.testComparableOutsideFailMessage: Double 'valueA'(0.122) is outside Double range [0.124;0.123]. Extra info goes here.*

*DoubleOutsideTest.testComparableOutsideFailComparableMax: Double 'valueA'(1.7976931348623157E308) is outside Double range [4.9E-324;1.7976931348623155E308]. Extra info goes here.*

*DoubleOutsideTest.testComparableOutsideFailComparableMin: Double 'valueA'(4.9E-324) is outside Double range [1.0E-323;1.7976931348623157E308].*

*DoubleOutsideTest.testComparableOutsideFailNoMessage: Double 'valueA'(0.121) is outside Double range [0.122;0.123].*
