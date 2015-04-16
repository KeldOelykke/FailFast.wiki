[ByteOutsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteOutsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailNoMessage() {
		byte valueA = 121;
		byte valueMin = 122;
		byte valueMax = 123;
		try
		{
			if(checker.isByteOutside(this, valueA, valueMin, valueMax))
			{
				failer.failByteOutside(this, "valueA");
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
		byte valueA = 122;
		byte valueMin = 124;
		byte valueMax = 123;
		try
		{
			if(checker.isByteOutside(this, valueA, valueMin, valueMax))
			{
				failer.failByteOutside(this, "valueA", "Extra info goes here");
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
		byte valueA = 123;
		byte valueMin = 123;
		byte valueMax = 124;
		if(checker.isByteOutside(this, valueA, valueMin, valueMax))
		{
			failer.failByteOutside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailComparableMin() {
		byte valueA = Byte.MIN_VALUE;
		byte valueMin = (Byte.MIN_VALUE + 1);
		byte valueMax = Byte.MAX_VALUE;
		try
		{
			if(checker.isByteOutside(this, valueA, valueMin, valueMax))
			{
				failer.failByteOutside(this, "valueA");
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
		byte valueA = Byte.MAX_VALUE;
		byte valueMin = Byte.MIN_VALUE;
		byte valueMax = (Byte.MAX_VALUE - 1);
		try
		{
			if(checker.isByteOutside(this, valueA, valueMin, valueMax))
			{
				failer.failByteOutside(this, "valueA", "Extra info goes here");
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
	public void testByteOutsideFailMinusZeroVsZero() {
		byte valueA = (0 + 1);
		byte valueMin = 0;
		byte valueMax = 0;
		try
		{
			if(checker.isByteOutside(this, valueA, valueMin, valueMax))
			{
				failer.failByteOutside(this, "valueA", "Extra info goes here");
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

*ByteOutsideTest.testByteOutsideFailMinusZeroVsZero: Byte 'valueA'(1) is outside Byte range [0;0]. Extra info goes here.*

*ByteOutsideTest.testComparableOutsideFailMessage: Byte 'valueA'(122) is outside Byte range [124;123]. Extra info goes here.*

*ByteOutsideTest.testComparableOutsideFailComparableMax: Byte 'valueA'(127) is outside Byte range [-128;126]. Extra info goes here.*

*ByteOutsideTest.testComparableOutsideFailComparableMin: Byte 'valueA'(-128) is outside Byte range [-127;127].*

*ByteOutsideTest.testComparableOutsideFailNoMessage: Byte 'valueA'(121) is outside Byte range [122;123].*
